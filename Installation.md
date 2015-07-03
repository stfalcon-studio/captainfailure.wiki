## Install RabbitMQ

I recommend to use latest version, so get it from https://www.rabbitmq.com/download.html

After it add new RabbitMQ user:

```
rabbitmqctl add_user captainfailure coolpassword
rabbitmqctl set_user_tags captainfailure administrator
rabbitmqctl set_permissions -p / captainfailure ".*" ".*" ".*"
```

## Create user, install RVM, install Ruby

```
useradd captainfailure
mkdir /home/captainfailure && chown captainfailure:captainfailure /home/captainfailure
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
source /home/captainfailure/.rvm/scripts/rvm
echo 'source /home/captainfailure/.rvm/scripts/rvm' >> ~/.bashrc
rvm install 2.2.2
```

RVM may ask to use sudo (for automatic dependency installation), you can temporarily add it, and remove after ruby installation:

```
visudo
#and add this line:
captainfailure  ALL=(ALL) NOPASSWD:ALL
```

Or you can run rvm install with --autolibs=0 and resolve dependencies manually.

## Install core app

```
#install bundler
gem install bundler
# download and unpack archive
wget https://github.com/stfalcon-studio/captainfailure/archive/v0.1.0.zip -O captainfailure.zip
unzip -d . captainfailure.zip 

```

```
# set up default env:
export RAILS_ENV=production
echo 'export RAILS_ENV=production' >> ~/.bashrc
# install libs:
bundle install --without development test
```
After it create DB in MySQL, user, and change config config/database.yml (production section)

Also you need to genereate tokens and add it to config/secrets.yml
```
production:
  secret_key_base: <add token>
  secret_token:    <add token>
```

Config smtp settings in config/environment.rb:
```
...
ActionMailer::Base.smtp_settings = {
    :address => 'localhost',
    :port => 25
}
```

And set your from email in config/application.rb

```
# run migrations
rake db:migrate
# load default data
rake captainfailure:default_settings
# and create first user
rake captainfailure:add_user
bundle exec rake assets:precompile
# start the server(you can use supervisor for start it after reboots):
unicorn_rails -c config/unicorn.rb -D
```