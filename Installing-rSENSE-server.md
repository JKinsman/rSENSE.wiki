_This install was done on a bare ubuntu 12.04 distro. _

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
