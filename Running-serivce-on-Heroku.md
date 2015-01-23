## Initialise webclient


## Set env vars

Keen.io

- `KEEN_PROJECT_ID`
- `KEEN_MASTER_KEY`
- `KEEN_READ_KEY`
- `KEEN_WRITE_KEY`

## Enable and confiugure Heroku add-on:

Enable : 

```bash
heroku addons:add newrelic:stark
```

Set env vars:

- `NEW_RELIC_APP_NAME` : 'Buildtime Trend as a Service (dev)'
- `NEW_RELIC_LICENSE_KEY` (set when enabling Heroku add-on)
- `NEW_RELIC_LOG` : 'stdout' (set when enabling Heroku add-on)
