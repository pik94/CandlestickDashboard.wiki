A list of environment variables to run the service.

| Variable | Description |
| -------- | ----------- |
| DEBUG | A type of running mode. If `True`, run in a production mode. If `False`, run in a debug one. |
| DB_TYPE| A type of database to connect. For example, SQLite, PostgreSQL etc |
| DB_HOST | A host where database is run. |
| DB_PORT | A port where database is run. |
| DB_NAME | Database name. |
| DB_USER | Database user. |
| DB_PASSWORD | Database user's password. |
| HOST | An API host where the API will be deployed. |
| PORT | An API port which the API listens. |
| WORKERS | Gunicorn workers. It's recommended to set as `2*cpu_cores + 1`. To learn more, check the Gunicorn [docs](https://docs.gunicorn.org/en/stable/run.html). |
| CRLF_TOKEN | CRLF token. Write any long value. |
| LOG_DIR | A directory where log files are written. |

