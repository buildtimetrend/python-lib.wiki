## Install required services

    sudo apt-get install rabbitmq-server

## Run instances

    python service.py
    celery worker -A tasks -l INFO
