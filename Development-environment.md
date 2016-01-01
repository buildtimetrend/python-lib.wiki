## Install required services

    sudo apt-get install rabbitmq-server
    sudo rabbitmq-plugins enable rabbitmq_management

## Run instances

    python service.py
    utils/start_worker.sh

# RabbitMQ management

Management interface available on [http://localhost:15672](http://localhost:15672)

Or using commandline `rabbitmqctl`

# using Vagrant

## setup

    vagrant box add 'ubuntu/trusty64'

The configfile is in `VagrantFile`

## start

    vagrant up
    vagrant ssh

## stop

    vagrant halt
