# Standalone Dashboard

The dashboard is JavaScript based, so all you need is your favorite browser and a text editor.

* Install the dashboard project as described in the [README file](https://github.com/buildtimetrend/dashboard#usage)
* create a `config.js` file in the root of the dashboard project, or download a [working `config.js`](http://buildtimetrend-dev.herokuapp.com/dashboard/buildtimetrend/python-lib/config.js) (with a generated read key) from the development instance of the service.
* Open the `index.html` page for the project dashboard

The JavaScript and CSS files can be found in the `assets` folder

# Buildtime Trend Service

## Using Vagrant

Start vagrant and use the service at : [http://localhost:5000](http://localhost:5000)

### setup

    apt-get install vagrant ansible
    ansible-galaxy install buildtimetrend.python_deps
    ansible-galaxy install Stouts.rabbitmq
    vagrant plugin install vagrant-vbguest
    vagrant box add 'ubuntu/vivid64'
    vagrant up --provision

#### config files

- `VagrantFile` : the vagrant configfile
- `provisioning\playbook.yml` : ansible config file

### start

    vagrant up && vagrant ssh

### stop

    vagrant halt

## RabbitMQ management

Use the webbased management interface : 

* Url : [http://localhost:15672](http://localhost:15672)
* username : admin
* password : admin

Or use commandline `rabbitmqctl`
