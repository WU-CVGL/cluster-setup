# PyPI cache (proxpi)

The `proxpi` service in [`docker-compose.yml`](../docker-compose.yml) runs [proxpi](https://github.com/EpicWink/proxpi), a caching proxy of the PyPI simple index, for the nodes and the Determined tasks. What it serves and how clients use it: [PyPI cache](../../docs/04_Setup_Supplementary_Services.md#pypi-cache).

- Index: the BFSU mirror (`https://mirrors.bfsu.edu.cn/pypi/web/simple/`).
- URL: `http://192.168.233.8:5000/index/` (cluster network), `http://10.0.1.68:5000/index/` (campus).
- Files: `data/` (gitignored, on the VM's local disk), capped by `PROXPI_CACHE_SIZE` (bytes, an integer only); the least-used files go first. They survive restarts; the index listings are kept in memory only.
- On a cache miss, proxpi can redirect the client to BFSU while it downloads the file in the background. Clients need direct access to the mirror.

## Operations

```bash
docker compose up -d proxpi                    # in services/
docker compose ps proxpi                       # (healthy): GET /health answers
docker compose logs --tail 50 proxpi
curl http://192.168.233.8:5000/index/numpy/    # a project's listing
```

A new release on the mirror shows up within `PROXPI_INDEX_TTL` (30 minutes). To refresh at once:

```bash
curl -X DELETE http://192.168.233.8:5000/cache/<project>   # one project's listing
curl -X DELETE http://192.168.233.8:5000/cache/list        # the list of projects
```

To empty the file cache, stop the service, delete the contents of `data/` and start it again.

Proxpi waits for every configured index before returning a fresh project listing. A slow extra index can therefore stall pip even when BFSU has the requested file. For a version missing from the mirror, use `pip install --index-url https://pypi.org/simple/ <package>` for that request.
