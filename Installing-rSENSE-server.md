_This install was done on a bare ubuntu 12.04 distro._

## Install RVM
First make sure apt is up to date:
`sudo apt-get update`

We need curl to install rvm:
`sudo apt-get install curl`

Install rvm (restart shell after):
`\curl -L https://get.rvm.io | bash -s stable`

Add the following to your .bashrc: `source ~/.rvm/scripts/rvm`

Run `rvm requirements` to see what you need to install

I needed to install the following 

`sudo apt-get install libreadline6-dev zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev autoconf libgdbm-dev libncurses5-dev automake libtool pkg-config libffi-dev bison`

## Install Ruby
Install ruby 1.9.3

`rvm install 1.9.3`

Make it default 

`rvm use 1.9.3 --default`

## Install Rails
Get current gems

`rvm rubygems current`

Install rails

`gem install rails`

## Install MongoDB
Import 10gen GPG key

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10`

Add mongo to sources list

`echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/10gen.list`

`sudo apt-get update`

`sudo apt-get install mongodb-10gen`

You will need to create the folders (with permissions) that mongo will almost certainly complain about not having. Usually /data/db

## Install Passenger
Passenger will complain if you dont have these first

`sudo apt-get install libcurl4-openssl-dev apache2-mpm-prefork apache2-prefork-dev libapr1-dev libaprutil1-dev`

Install Passenger

`gem install passenger`

Install Passenger module

`passenger-install-apache2-module` 

## Set Up rSENSE
Clone the repository

`git clone git://github.com/isenseDev/rSENSE.git`

Run Migrations

`rake db:migrate RAILS_ENV="production" `

Precompile Assets

`bundle exec rake assets:precompile`