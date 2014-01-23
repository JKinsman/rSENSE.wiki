_This install was done on a bare ubuntu 12.04 distro._

## Create an "rsense" user

`adduser rsense`

`adduser rsense sudo`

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

`sudo apt-get install vim git build-essential libcurl4-openssl-dev apache2-mpm-prefork apache2-prefork-dev libapr1-dev libaprutil1-dev`

Install Passenger

`gem install passenger`

Install Passenger module

`passenger-install-apache2-module`

Make sure to copy the Apache config blurbs to /etc/apache2/conf.d/passenger.conf and /etc/apache2/sites-available/rsense

`a2ensite rsense`

`a2dissite default`

`a2dissite default-ssl`

## Set Up rSENSE
Clone the repository

`git clone git://github.com/isenseDev/rSENSE.git`

`cd rSENSE`

`bundle install`

`RAILS_ENV="production" rake db:create # May not be needed`

`RAILS_ENV="production" rake db:schema:load`

`RAILS_ENV="production" bundle exec rake assets:precompile`

## Set the server hostname correctly

`sudo hostname whatever`

Edit /etc/hostname so it persists across reboots.

## Install some more rSENSE prereqs

`sudo apt-get imagemagick zip`

## Restart apache to make it work

`sudo service apache2 restart`

## Copy out any utility scripts you want.

In the `doc` directory, there's a git post-merge script which can optionally go in .git/hooks and a deploy.rb script that goes in $HOME.