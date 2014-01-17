_This install was done on a bare ubuntu 12.04 distro._

## Create an "rsense" user

adduser rsense
adduser rsense sudo

## Install RVM
First make sure apt is up to date:
`sudo apt-get update`

Install rvm (restart shell after):
`\curl -L https://get.rvm.io | bash -s stable`
`source /home/rsense/.rvm/scripts/rvm`
`rvm requirements`

## Install Ruby
Install latest Ruby

`rvm install 2.1.0`

## Install apache and postgres

`sudo apt-get install apache2 apache2-dev postgresql postgresql-client libpq-dev pwgen`

`sudo su - postgres`
`createuser -dRS rsense`
`createdb -Eutf8 -Orsense rsense_production`

## Install Passenger
Passenger will complain if you dont have these first

`sudo apt-get install libcurl4-openssl-dev apache2-mpm-prefork apache2-prefork-dev libapr1-dev libaprutil1-dev`

Install Passenger

`gem install passenger`

Install Passenger module

`passenger-install-apache2-module`

Make sure to copy the Apache config blurbs to /etc/apache2/conf.d and /etc/apache2/sites-available

## Set Up rSENSE
Clone the repository

`git clone git://github.com/isenseDev/rSENSE.git`

`bundle install`
`rake db:schema:load RAILS_ENV="production" `
`bundle exec rake assets:precompile`

## Restart apache to make it work

`sudo service apache2 restart`