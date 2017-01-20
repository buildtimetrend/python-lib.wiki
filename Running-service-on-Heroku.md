## Initialise webservice

```bash
heroku login
heroku create
```

## View current apps

```bash
heroku apps
```

## View logs

```bash
heroku logs --app=APP_NAME
```

## Set env vars

Keen.io (Visit the [Keen.io](https://keen.io/) website to create an account)

- `KEEN_PROJECT_ID`
- `KEEN_MASTER_KEY`
- `KEEN_READ_KEY`
- `KEEN_WRITE_KEY`

## Enable and configure Heroku add-ons:

Enable : 

```bash
heroku addons:create rabbitmq-bigwig:pipkin --app=APP_NAME
heroku addons:create newrelic:wayne --app=APP_NAME
heroku addons:add papertrail --app=APP_NAME
```

Set env vars:

- `RABBITMQ_BIGWIG_URL` : 'amqp://user:password@hostname' (set when installing cloudamqp instance)
- `BTT_AMQP_URL` : 'amqp://user:password@hostname' (assign RABBITMQ_BIGWIG_URL value)
- `BROKER_POOL_LIMIT` : 1 (use '1' on a free RabbitMQ plan, see [RabbitMQ on Heroku](https://devcenter.heroku.com/articles/cloudamqp#celery))
- `NEW_RELIC_APP_NAME` : 'Buildtime Trend as a Service (dev)'
- `NEW_RELIC_LICENSE_KEY` (set when enabling Heroku add-on)
- `NEW_RELIC_LOG` : 'stdout' (set when enabling Heroku add-on)
- `NEW_RELIC_CONFIG_FILE` : newrelic.ini
