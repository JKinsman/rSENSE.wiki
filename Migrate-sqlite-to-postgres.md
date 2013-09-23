Before pulling the git patch:

    # Important! Save the data.
    RAILS_ENV=production rake db:data:dump

    # Install and set up postgres server
    sudo apt-get install postgresql postgresql-client libpq-dev pwgen
    sudo su - postgres
    createuser -dRS rsense
    createdb -Eutf8 -Orsense rsense_production

Then

    # Pull the branch
    git pull whatever
    bundle install

After pulling the patch

    # Create the postgres production database
    RAILS_ENV=production rake db:create db:schema:load
    RAILS_ENV=production rake db:data:load