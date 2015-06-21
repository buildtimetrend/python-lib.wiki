## Install required services

    sudo apt-get install rabbitmq-server
    sudo rabbitmq-plugins enable rabbitmq_management

## Run instances

    python service.py
    celery worker -A tasks -l INFO

# RabbitMQ management

Management interface available on [http://localhost:15672](http://localhost:15672)

Or using commandline `rabbitmqctl`
