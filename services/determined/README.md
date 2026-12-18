# Determined Configuration Files

The cluster runs our fork, [WU-CVGL/determined](https://github.com/WU-CVGL/determined), version `0.46.0`, with its images `ghcr.io/wu-cvgl/determined-master` and `ghcr.io/wu-cvgl/determined-agent`. Install the fork's `det` CLI first (see [docs/01](../../docs/01_First-time_Setup_of_Cluster_Nodes.md#install-determined-ai-systemwide)). Keep the CLI on the master's version. Agents stay on an older release when a release changes only the master or the WebUI, as the fork's [distribution guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/distribution.md) states for each version (0.43.0: agents on 0.42.2, unchanged since). The fork has no version gate, so mixed versions work during a rolling agent upgrade; the fork's [hot upgrade guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/hot-upgrade.md) says which mixes were tested.

- [Configuration file](../system-configurations/etc/determined/master.yaml): a copy of the master's `master.yaml`, without secrets.

## Master

The master runs on the core VM (`cvglcorevm`) as a container started with `docker run`. Do not use `det deploy local master-up`: it stops and recreates the database container. The database is the container `determined_determined-db_1` (`postgres:10.14`, volume `determined_determined-db-volume`, network alias `determined-db`) from the original `det deploy local`; leave it as it is.

Each master version has its own deploy directory `~/determined-deploy/<version>-<yyyymmdd>/` (mode 700, files mode 600) with:

- `master.yaml`: the configuration (the [copy in this repo](../system-configurations/etc/determined/master.yaml) has no secrets).
- `master.env`: `DET_MASTER_HTTP_PORT`, `DET_DB_PASSWORD` and `DET_LOG_INFO`.

The code-server tarballs that the master serves to the shells' `vscode` service (`interactive.code_server` in `master.yaml`) are in `~/determined-deploy/code-server/`, shared by all versions and mounted at `/srv/determined/code-server`. Copy the release's `code-server-<version>-linux-amd64.tar.gz` there; the master checks it against `sha256` and downloads a missing one. The shells keep code-server in the shared cache `/datasets/determined-cache/code-server` (mode 1777 on the datasets share), which `task_container_defaults.bind_mounts` mounts at `/var/cache/determined/code-server` in every task container, so one copy serves all users.

Start the master from it, with the image pinned by its digest (`docker images --digests ghcr.io/wu-cvgl/determined-master` after the pull):

```bash
D=~/determined-deploy/<version>-<yyyymmdd>
docker run -d --name determined-master-<version> --restart unless-stopped \
    --network determined_default -p 8080:8080 --env-file $D/master.env \
    -v /shared/determined_shared_fs:/determined_shared_fs \
    -v $D/master.yaml:/etc/determined/master.yaml:ro \
    -v ~/determined-deploy/code-server:/srv/determined/code-server \
    ghcr.io/wu-cvgl/determined-master@<digest> --config-file /etc/determined/master.yaml
```

The WebUI, https://gpu.cvgl.lab, goes through [NGINX](../nginx/build/nginx.conf). The master's session cookie is HttpOnly; NGINX must forward the `Host` header unchanged (`proxy_set_header Host $host`).

### Changing master.yaml

`master.yaml` is bind-mounted as a single file. Edit it in place: `cp` the new version onto it, or use an editor that writes in place. Never replace it with `mv`: the running container keeps reading the old file. Then restart the master and check what it reads:

```bash
docker restart determined-master-<version>
docker exec determined-master-<version> cat /etc/determined/master.yaml
```

A restart is a short master outage; running tasks continue (see the time limits in [Upgrade](#upgrade)).

### Backups

Back up the database before an upgrade, into `~/determined-deploy/backups/` (mode 700), and check that the dump can be read:

```bash
B=~/determined-deploy/backups
docker exec determined_determined-db_1 pg_dump -U postgres -Fc -Z 6 determined > $B/determined-<old version>-<yyyymmdd>.dump
docker exec determined_determined-db_1 pg_dumpall -U postgres --globals-only > $B/globals-<old version>-<yyyymmdd>.sql
docker exec -i determined_determined-db_1 pg_restore -l < $B/determined-<old version>-<yyyymmdd>.dump | head
```

Save the [pool access](#pool-access) next to each dump. Run this where `det` is logged in as an administrator, then put the file into `~/determined-deploy/backups/` on core:

```bash
det resource-pool access list --json > pool-access-<old version>-<yyyymmdd>.json
```

Restoring a dump loses the access changes made after it, and a dump from before 0.42.0 has no access, so every pool is public. Restrict and grant again from the saved file. A master before 0.42.0 ignores the access: every pool is public while it runs, and the restrictions apply again unchanged under a master of 0.42.0 or later.

The old version's deploy directory keeps its `master.yaml` and `master.env`. Delete the dumps once the upgrade is verified.

### Upgrade

The master and the agents can be replaced while tasks run (hot upgrade) when the release allows it: see the fork's [hot upgrade guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/hot-upgrade.md) and the release notes. In short:

1. Install the new CLI system-wide on the login node, where users run `det` ([docs/01](../../docs/01_First-time_Setup_of_Cluster_Nodes.md#install-determined-ai-systemwide)), and set the new version where the docs state the deployed one: `DET_VERSION` in the [users' guide](https://github.com/WU-CVGL/cluster-user-guide/blob/master/docs/Determined_AI_User_Guide.md) and its Chinese page, and in this repo `docs/01`, `docs/03` and the top of this page (`git grep -n '<old version>'`). Pull the new images on core (`determined-master`) and on every GPU node (`determined-agent`); pulling does not touch running containers.
2. Back up the database ([Backups](#backups)).
3. Create the new deploy directory with copies of the old `master.yaml` and `master.env`:

    ```bash
    install -d -m 700 ~/determined-deploy/<version>-<yyyymmdd>
    cp -p ~/determined-deploy/<old version>-<yyyymmdd>/{master.yaml,master.env} ~/determined-deploy/<version>-<yyyymmdd>/
    ```

4. Stop the old master and keep its container for a rollback:

    ```bash
    docker update --restart=no determined-master-<old version>
    docker stop determined-master-<old version>
    ```

5. Start the new master ([Master](#master)) and check its log for the new version and the database migration:

    ```bash
    docker logs determined-master-<version> 2>&1 | grep -E 'Determined master|migrated from|no migrations|views'
    ```

6. Check `det master info` (the new version), `det agent list` (every agent back), `det resource-pool list-dynamic` (every pool `Ready`) and the running tasks.
7. Replace the agents, one node at a time ([Agents](#agents)).

0.43.0 removes notebooks and runs two database migrations: end the notebooks and take the dump first ([Backups](#backups)); the upgrade deletes the notebook records with their logs. Create `~/determined-deploy/code-server/` with the tarball and the shared cache ([Master](#master)) before the new master starts.

0.43.1 has no migration, and agents stay on their version. It puts the TensorBoard task behind the master proxy's token: TensorBoard tasks that are running or queued at the upgrade keep their old TensorBoard, without the token, until they end. Before the swap, list every user's with `det tensorboard list --all` and kill them; their owners start them again afterwards, and the event data is untouched. The new `master.yaml` also sets the cluster's default task image, pip's cache variables and the Prometheus address on the cluster LAN ([Configuration file](../system-configurations/etc/determined/master.yaml)).

0.44.0 removes the TensorBoard task type and runs seven database migrations, and agents stay on 0.42.2. The upgrade deletes the TensorBoard task records with their logs, not their event files. Before step 1 replaces the 0.43.1 CLI, kill as an administrator every task that `det tensorboard list --all` lists, until it shows each one as `TERMINATED`; then take the dump ([Backups](#backups)). Remove `tensorboard_timeout` from the new `master.yaml`: the 0.44.0 master does not start with it. The migrations run before the master accepts agents and count toward the outage; the master then rebuilds the cluster usage history and keeps the earlier aggregates in `resource_aggregates_legacy`. A TensorBoard task still running at the swap keeps its container with no record in Determined: find and kill such containers on every agent host as the fork's [distribution guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/distribution.md) shows. Allocations from before the upgrade count as GPUs on the user pages only when their task container recorded GPUs; classify the rest with the administrator statements in the fork's [historical cluster usage guide](https://github.com/WU-CVGL/determined/blob/main/docs/manage/historical-cluster-usage-data.rst#user-pages).

0.44.1 has no migration, and agents stay on 0.42.2. `GetAgents` can return each GPU's memory and power readings from the DCGM-Exporter. They need the exporters to run with the counters of [`default-counters.csv`](../node-exporter/default-counters.csv); a reading whose gauge is not exported is null.

0.45.0 adds a table for disabled agents. Agents can stay on 0.42.2. Update the exporters before the master and the MCP client afterwards. `GetAgents` reports total memory and the configured and maximum power limits. Task measurements are available through `GetTaskResources`.

0.46.0 adds independent Resources sharing. Its cluster policy starts with the Logs settings. Existing jobs have no explicit Resources audience, so readers with title and task access may see historical charts even when logs are private. Upgrade the master before the MCP client. Agents can stay on 0.42.2.

Time without a master: agents exit after about 145 s and Docker restarts them; once the master is back they reconnect and reattach their running task containers. Tasks that write output are killed after about 11 minutes without a master. Keep every master outage, also a restart after a configuration change, well under ten minutes.

### Rollback

Back up the database, then stop the new master and start the old one again (a binary swap):

```bash
docker update --restart=no determined-master-<version>
docker stop determined-master-<version>
docker update --restart=unless-stopped determined-master-<old version>
docker start determined-master-<old version>
```

This works only when the old master starts against the migrated database with the `master.yaml` of its own deploy directory. The preconditions are in the fork's [hot upgrade](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/hot-upgrade.md) and [dynamic resource pools](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/dynamic-pools.md) guides. In particular, the old `master.yaml` must not define a pool that is now a dynamic pool (after a pool conversion, remove the pools from it too, in place), and must not have settings that only the new version knows. Otherwise roll back cold: stop the agents and the master, restore the backup, and start the previous version.

A rollback from 0.43.0 is a restore: stop the 0.43.0 master, restore the dump taken before the upgrade, and start the 0.42.5 master. A 0.42.5 master refuses a `master.yaml` with the `interactive` section: remove it. With the master stopped, the restore drops and recreates the database, so that no 0.43.0 object stays:

```bash
docker exec -i determined_determined-db_1 bash -c 'dropdb -U postgres determined && createdb -U postgres determined && pg_restore -U postgres -d determined --no-owner' < ~/determined-deploy/backups/determined-<old version>-<yyyymmdd>.dump
```

A rollback from 0.43.1 to 0.43.0 is the binary swap above. First end the TensorBoard tasks and the shells with the `tensorboard` service that started under 0.43.1: a 0.43.0 master does not send their token.

A rollback from 0.44.0 is a restore, as from 0.43.0: stop the 0.44.0 master, restore the dump taken before the upgrade with the command above, start the 0.43.1 master and put the 0.43.1 CLI back on the login node. Agents stay. A 0.43.1 master on the upgraded database without the restore cannot start a shell with JupyterLab and does not enforce job privacy. Roll back further only from the restored 0.43.1.

A rollback from 0.44.1 to 0.44.0 is the binary swap above, with the 0.44.0 CLI back on the login node.

For a rollback from 0.45.0, swap the master image and CLI back to 0.44.1. Check disabled agents after the swap, since 0.44.1 ignores the disable table.

For a rollback from 0.46.0, restore the previous MCP client and swap the master image and CLI back to 0.45.0. The older master ignores Resources sharing settings.

## Agents

Every GPU node runs one agent container, `det-agent-<hostname>`, started with `docker run`. Its hostname (`cvgl-node01` to `cvgl-node08`, and `s8030`) is the agent ID. `<master ip>` is the master's address (`DET_MASTER` in the login node's `/etc/environment`), `<pool>` the node's pool from the table below:

```bash
docker run -d --name det-agent-<hostname> --hostname <hostname> --network host --restart unless-stopped --init \
    --gpus 'all,"capabilities=gpu,utility"' --label ai.determined.type=agent \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -e DET_MASTER_HOST=<master ip> -e DET_MASTER_PORT=8080 -e DET_RESOURCE_POOL=<pool> \
    ghcr.io/wu-cvgl/determined-agent:<version> run
```

`--gpus 'all,"capabilities=gpu,utility"'` passes all GPUs; to leave one out of the slots see [Leaving out a faulty GPU](#leaving-out-a-faulty-gpu). Docker rejects `--gpus '"all,capabilities=gpu,utility"'` (`unexpected key 'all,capabilities'`), and `--gpus '"capabilities=gpu,utility"'` (no `all`, no `device=`) gives the container only one GPU. Check the slots with `det agent list` or `docker logs det-agent-<hostname>` ("detected compute devices").

s8030 is not on the cluster network: it sits behind its own NAT gateway, which campus hosts see as 10.13.95.101. A WireGuard tunnel to core, the master's host, gives it an address the master can reach: `wg0` is `172.30.233.1` on core (UDP port 51820) and `172.30.233.2` on s8030, each `AllowedIPs` lists only the other end, and s8030 keeps the tunnel open with `PersistentKeepalive = 25` (`/etc/wireguard/wg0.conf` on both, `wg-quick@wg0` enabled; the private keys are in `/etc/wireguard/wg0.key`). Its agent connects with `DET_MASTER_HOST=172.30.233.1`, so the master reaches task ports through the tunnel and shells, TensorBoards and `proxy_ports` work. A task that sets `http_proxy`/`https_proxy` must list `172.30.233.1` in `no_proxy`, or it cannot reach the master. s8030 reaches the NAS servers at their campus addresses: its `/etc/hosts` maps `nas.cvgl.lab` to `10.0.1.70` and `nas2.cvgl.lab` to `10.0.1.89`, and the NFS shares that the nodes mount list `10.13.95.101` in their hosts. Its Docker daemon pulls through `http://10.0.1.68:59889`.

`det deploy local agent-up <master ip> --agent-resource-pool=<pool>`, with the CLI of the same version, starts the same container with all GPUs; it cannot take a GPU list.

To replace an agent, e.g. with a new version, pull the new image first, then on its node:

```bash
docker stop det-agent-<hostname>
docker update --restart=no det-agent-<hostname>
docker rename det-agent-<hostname> det-agent-<hostname>-<old version>   # kept for a rollback
```

Start the new container with the same settings (`docker run` above, with the old container's arguments after the image, e.g. `run --exclude-gpus <UUID>`: `docker inspect -f '{{json .Args}}' det-agent-<hostname>-<old version>` shows them) and check that `det agent list` shows the agent with the same slot count. With the same GPUs and pool, the new agent reattaches the running task containers (see [Restarting or replacing an agent](#restarting-or-replacing-an-agent)). Remove the old container once the new version has proven itself.

`<pool>` is one of these pools:

| Pool | Hardware | Nodes |
| :--- | :--- | :--- |
| `32c64t_256_3090` | 2x AMD Epyc 7302, 256 GiB RAM, RTX 3090 | node01 |
| `48c96t_512_3090` | 2x AMD Epyc 7402, 512 GiB RAM, RTX 3090 | node03, node04 |
| `48c96t_512_4090` | 2x AMD Epyc 7402, 512 GB RAM, RTX 4090 | node02 |
| `64c128t_512_4090` | 2x AMD Epyc 7543, 512 GB RAM, RTX 4090 | node05 |
| `128c256t_1536_4090` | 2x AMD Epyc 9554, 1536 GB RAM, RTX 4090 | node06 |
| `128c256t_1536_4090_48` | 2x AMD Epyc 9554, 1536 GB RAM, RTX 4090 48G | node07 |
| `128c256t_1536_6000Ada` | 2x AMD Epyc 9554, 1536 GB RAM, RTX 6000 Ada | node08 |
| `64c128t_1024_170hx_64` | AMD Epyc 7J13, 1024 GB RAM, CMP 170HX | none; [restricted](#pool-access) |
| `64c128t_512_170hx_5060ti` | AMD Epyc 7J13, 512 GB RAM, 3x CMP 170HX and 2x RTX 5060 Ti | s8030; [restricted](#pool-access) |
| `temp` | none | none (for temporary use) |

All of them are dynamic pools ([Dynamic resource pools](#dynamic-resource-pools)). The master also has the built-in `default` pool, which is static and empty: an agent without `DET_RESOURCE_POOL` joins it. Tasks that name no pool run in the default pools set in `master.yaml`: `48c96t_512_3090` with GPUs, `128c256t_1536_4090` without.

Pick the pool that matches the node's hardware (see the hardware tables in the [top-level README](../../README.md#hardware-information)) and check the current assignment with `det agent list` before restarting an agent.

## Agent operations

### Restarting or replacing an agent

The master keeps a disconnected agent for `agent_reconnect_wait` (10 minutes on all named pools) so that it can reconnect without losing its tasks. Within that window the master treats a new agent with the same ID (the node's hostname) as the old one coming back:

- Same GPUs and pool: the agent is restored and its running task containers are reattached. Restarting the agent container (`docker restart`) is safe this way.
- Different slots (another GPU count, GPU list or exclude list) or resource pool: the master stops the agent and fails every task that ran on it, also on GPUs that did not change; the restarted agent kills task containers it is not told to reattach. This is by design: the master accepts a reconnect only when every slot ID still has the same GPU.

Rules:

1. Never change an agent's GPU set, exclude list or pool while tasks run on it: `det agent disable --drain <agent>` and wait until nothing runs on it first.
2. After stopping or removing an agent container, wait until `det agent list` no longer lists the agent (up to `agent_reconnect_wait`) before starting one with a different GPU set, exclude list or pool. Masters without the fork fix [WU-CVGL/determined#24](https://github.com/WU-CVGL/determined/pull/24) otherwise drop the new agent one `agent_reconnect_wait` later: it stays connected, but `det agent list` no longer shows it and the API answers `agent '<agent>' not found`. There is no API or CLI command to remove an agent from the master.

- `det deploy local agent-down` stops and removes the container named `--agent-name` (default `det-agent-<hostname>`, the name of the nodes' agent containers); `--all` removes every container labelled `ai.determined.type=agent`, including old agent containers kept stopped for a rollback. A container with another name is not found: stop it with `docker rm -f` before `agent-up`.
- Never run two agent containers with the same agent ID on a node: the master accepts only one connection per ID, and the other one restarts in a loop with `websocket already connected` (`docker ps` shows `Restarting`).

### Leaving out a faulty GPU

Give the agent all GPUs and name the faulty one with `--exclude-gpus` after `run`. The agent reports the GPU, so `det agent describe` and the resource pool page show it as excluded, but never offers it as a slot: no task gets it, and this survives reboots and reconnects. The other slots keep their `nvidia-smi` index, so the slot IDs have a gap. Name the GPU by its UUID (`nvidia-smi --query-gpu=pci.bus_id,uuid --format=csv,noheader`), never by index; an entry that matches no GPU stops the agent. There is no environment variable for it. The slots change, so follow the rules above:

```bash
docker run -d --name det-agent-<hostname> --hostname <hostname> --network host --restart unless-stopped --init \
    --gpus 'all,"capabilities=gpu,utility"' --label ai.determined.type=agent \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -e DET_MASTER_HOST=<master ip> -e DET_MASTER_PORT=8080 -e DET_RESOURCE_POOL=<pool> \
    ghcr.io/wu-cvgl/determined-agent:<version> run --exclude-gpus <faulty GPU UUID>
```

node01 runs this way and leaves out its GPU at `81:00.0`, so its slots are 0-3 and 5-7. Check the slots with `det slot list` or `docker logs det-agent-<hostname>` ("excluded by exclude_gpus, not a slot").

Agents before fork 0.41.0 refuse `--exclude-gpus`. Before rolling an agent back to such a version, hide the GPU from its container instead. That agent does not see the GPU at all, so the GPU is missing from the topology, and the slots after it move down by one: drain first, as for any slot change.

```bash
GPUS=$(nvidia-smi --query-gpu=pci.bus_id,uuid --format=csv,noheader | grep -v '^<faulty bus id>' | cut -d' ' -f2 | paste -sd,)
docker run -d --name det-agent-<hostname> --hostname <hostname> --network host --restart unless-stopped --init \
    --gpus "\"device=$GPUS\",\"capabilities=gpu,utility\"" --label ai.determined.type=agent \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -e DET_MASTER_HOST=<master ip> -e DET_MASTER_PORT=8080 -e DET_RESOURCE_POOL=<pool> \
    ghcr.io/wu-cvgl/determined-agent:<version> run
```

`det slot disable <agent> <slot>` only keeps the scheduler off a slot until the next `det agent enable`/`disable`, reconnect, agent restart or master restart, which all reset it. Use it only as a stopgap. With [NUMA packing](../../docs/06_GPU_Topology.md#choosing-gpus-for-a-job) the choice of GPUs is predictable, and a faulty GPU that shows no NVML error or critical XID is chosen like a healthy one, so a faulty GPU 0 (nodes 02-08) or slot 5 (node01) gets the first 1-GPU task on an idle node. Once its slot is enabled again, such a GPU takes every task whose set includes it, restarts included. Anything outside Determined (other containers, monitoring, `nvtop`) still reaches an excluded or hidden GPU; if the GPU's fault affects the host, also leave it out of such tools.

## Dynamic resource pools

Every named pool is a dynamic pool of our fork, stored in the master's database: see the fork's [dynamic resource pools guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/dynamic-pools.md). The pools that were in `master.yaml` were adopted (`det resource-pool adopt`, with the entry copied verbatim) and then removed from it. `master.yaml` has no `resource_pools` key, so the master adds the built-in, empty `default` pool; it stays static, which keeps a rollback to 0.40.1 a binary swap. A pool without its own `scheduler` or `task_container_defaults` uses those of `master.yaml`, like a `master.yaml` pool.

- List the pools: `det resource-pool list-dynamic` shows each pool's `State`, `Revision`, `Active` (the revision the master runs) and `Pending restart`; `--json` adds the saved specs.
- Change a pool: edit its file below and run `det resource-pool update <pool> <pool>.yaml`. The file replaces the whole spec (a key left out falls back to its default). The change takes effect at the next master restart ([Changing master.yaml](#changing-masteryaml) shows how to restart).
- Add a pool: `det resource-pool create`, see [Add a resource pool](../../docs/03_Setup_DeterminedAI.md#add-a-resource-pool).
- Pools cannot be renamed or deleted.
- Never add a pool to `master.yaml`: the master refuses to start when a pool there has the name of a dynamic pool, unless it is the identical entry of an adopted pool.

The spec of each pool is kept in [`resource-pools/`](resource-pools/); the database holds the live one:

- [`32c64t_256_3090`](resource-pools/32c64t_256_3090.yaml)
- [`48c96t_512_3090`](resource-pools/48c96t_512_3090.yaml)
- [`48c96t_512_4090`](resource-pools/48c96t_512_4090.yaml)
- [`64c128t_512_4090`](resource-pools/64c128t_512_4090.yaml)
- [`128c256t_1536_4090`](resource-pools/128c256t_1536_4090.yaml)
- [`128c256t_1536_4090_48`](resource-pools/128c256t_1536_4090_48.yaml)
- [`128c256t_1536_6000Ada`](resource-pools/128c256t_1536_6000Ada.yaml)
- [`64c128t_1024_170hx_64`](resource-pools/64c128t_1024_170hx_64.yaml)
- [`64c128t_512_170hx_5060ti`](resource-pools/64c128t_512_170hx_5060ti.yaml)
- [`temp`](resource-pools/temp.yaml)

## Pool access

Every pool is public unless an administrator restricts it. A restricted pool takes new work only from administrators, who always pass, and from the users granted access to it. Manage access with `det resource-pool access` (`det rp access`) as an administrator, or on the **Pool Access** tab of **Admin Settings** in the WebUI. Grant first, then restrict, so that no user is refused in between:

```bash
det resource-pool access list
det resource-pool access grant <pool> <user> [<user> ...]
det resource-pool access set <pool> --mode restricted
det resource-pool access revoke <pool> <user> [<user> ...]
det resource-pool access set <pool> --mode public      # keeps the grants
```

- A new pool is public once it is `Ready`. To restrict it, restrict and grant its name before `det resource-pool create`: a name can be restricted before the pool exists. The spec of [`64c128t_1024_170hx_64`](resource-pools/64c128t_1024_170hx_64.yaml) lists the commands.
- A user without access sees the pool in pool lists with `usable` false, striped and tagged **Restricted** in the WebUI and not selectable in its pool pickers (`resource_pool_access.hide_unusable_pools: true` in `master.yaml` hides it instead), and gets `403` (`PermissionDenied`) on submit, also when the pool is the default of the workspace or the cluster: `user "<user>" may not use resource pool "<pool>": the pool is restricted; ...`.
- Access is checked when work enters a pool (submit, activate, continue, a move in the job queue), not while it runs: restricting a pool or revoking a grant stops nothing that runs.
- A master before 0.42.0 ignores the access: rolling the master back makes every pool public until a master of 0.42.0 or later runs again. Save the access with each database dump ([Backups](#backups)).

Details: the fork's [resource pool access guide](https://github.com/WU-CVGL/determined/blob/main/docs/maintenance/resource-pool-access.md).
