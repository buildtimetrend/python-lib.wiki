## Install required services

    sudo apt-get install rabbitmq-server
    sudo rabbitmq-plugins enable rabbitmq_management

## Run instances

    python service.py
    utils/start_worker.sh

# RabbitMQ management

Use the webbased management interface : 

* Url : [http://localhost:15672](http://localhost:15672)
* username : admin
* password : admin

Or use commandline `rabbitmqctl`

# Using Vagrant

## setup

    apt-get install vagrant ansible
    ansible-galaxy install Stouts.rabbitmq
    vagrant box add 'ubuntu/vivid64'
    vagrant up --provision

### config files

- `VagrantFile` : the vagrant configfile
- `provisioning\playbook.yml` : ansible config file

## start

    vagrant up
    vagrant ssh

## stop

    vagrant halt
