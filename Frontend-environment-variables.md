A list of dashboard env variables:

| Variable | Description |
| -------- | ----------- |
| TICKERS | Asset tickers to use in the dashboard. For example, MSFT, AAPL etc |
| BACKEND_API_URL | An backend API URL. |
| POLYGON_API_KEY | An API key to [polygon.io](https://polygon.io/) which is used as an extra source to get asset data. |
| POLYGON_BATCH_LIMIT | Max row number to fetch when requesting to [polygon.io](https://polygon.io/). No more than 50000. |
| LOG_DIR | A directory where log files are written. |
| HOST | Only for a docker run. A host where frontend is deployed. |
| PORT | Only for a docker run. A port which frontend listens. |