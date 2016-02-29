# Standalone Dashboard

The dashboard is JavaScript based, so all you need is your favorite browser and a text editor.

* Install the dashboard project as described in the [README file](https://github.com/buildtimetrend/dashboard#usage)
* create a `config.js` file in the root of the dashboard project, or download a [working `config.js`](http://buildtimetrend-dev.herokuapp.com/dashboard/buildtimetrend/python-lib/config.js) (with a generated read key) from the development instance of the service.
* Open the `index.html` page for the project dashboard

The JavaScript and CSS files can be found in the `assets` folder

# Using Vagrant

## setup

    apt-get install vagrant ansible
    ansible-galaxy install buildtimetrend.python_deps
    ansible-galaxy install Stouts.rabbitmq
    vagrant plugin install vagrant-vbguest
    vagrant box add 'ubuntu/trusty64'
    vagrant up --provision

#### config files

- `VagrantFile` : the vagrant configfile
- `provisioning\playbook.yml` : ansible config file

# Buildtime Trend Service

[Start vagrant](#start) and use the service at : 
- Python2 : [http://localhost:5002](http://localhost:5002)
- Python3 : [http://localhost:5003](http://localhost:5003)

### start

    vagrant up

This will start `python2` and `python3` instances, if you want to start a specific box, specify the box name with an extra parameter : 

    vagrant up python2

### ssh

    vagrant ssh

By default, this will ssh into box `python3`, if you want a different box, specify the box name as extra parameter : 

    vagrant ssh python2

### stop

    vagrant halt

## RabbitMQ management

Use the webbased management interface : 

* Url : 
  - Python2 : [http://localhost:15672](http://localhost:15672)
  - Python3 : [http://localhost:15673](http://localhost:15673)
* username : admin
* password : admin

Or use commandline `rabbitmqctl`

# Buildtime Trend Library

### start

    vagrant up && vagrant ssh

### run the unit tests

    cd /vagrant

run the python2 tests

    nosetests

or run the python3 tests

    nosetests3

### stop

    vagrant halt