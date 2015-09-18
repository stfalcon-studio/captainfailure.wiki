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
wget https://github.com/stfalcon-studio/captainfailure/archive/v0.5.1.zip -O captainfailure.zip
unzip -d . captainfailure.zip 

```

```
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
RAILS_ENV=production unicorn_rails -c config/unicorn.rb -D
```

Now go to http://yourdomain.com/settings/rabbitmq and add parameters for access to RabbitMQ.
After run consumer, wich processing reports from satellites. Supervisor config (apt-get install supervisor and place it in /etc/supervisor/conf.d/cf_report_processing.conf):

```
[program:cf_rp]
directory=/home/captainfailure/captainfailure
command=/home/captainfailure/.rvm/wrappers/ruby-2.2.2/rake captainfailure:reports_processing
environment=RAILS_ENV="production"
user=captainfailure
autostart=true
autorestart=true
```

```
/etc/init.d/supervisor start
#supervisorctl status
cf_rp                            RUNNING    pid 31743, uptime 0:04:08
```

Edit RabbitMQ configuration in satellite script:
```
opts = {host: '127.0.0.1', username: 'captainfailure', password: 'qwerty'}
satellite_name = 'my.example.com'
```


Then run first satellite (on the same server):
```
[program:cf_satellite]
directory=/home/captainfailure/captainfailure/bin
command=/home/captainfailure/.rvm/wrappers/ruby-2.2.2/ruby satellite_checker.rb
environment=RAILS_ENV="production"
user=captainfailure
autostart=true
autorestart=true
```

And add satellite on http://yourdomain.com/satellites

Also you need to add some cron-tasks:
```
RAILS_ENV=production
*       *       *       *       *       cd /home/captainfailure/captainfailure && /home/captainfailure/.rvm/wrappers/ruby-2.2.2/rake captainfailure:run_checks
*       *       *       *       *       cd /home/captainfailure/captainfailure && /home/captainfailure/.rvm/wrappers/ruby-2.2.2/rake captainfailure:process_old_checks
15      04      *       *       *       cd /home/captainfailure/captainfailure && /home/captainfailure/.rvm/wrappers/ruby-2.2.2/rake captainfailure:reports_clean
15      03      *       *       *       cd /home/captainfailure/captainfailure && /home/captainfailure/.rvm/wrappers/ruby-2.2.2/rake captainfailure:availability_stats
```
Check yours paths, it can be different.

Now you can add notifications, create servers and checks.

## Add satellites on remote servers

```
useradd cf-satellite
mkdir /home/cf-satellite
chown cf-satellite:cf-satellite /home/cf-satellite/
aptitude install ruby rubygems supervisor
gem install bunny httpclient
```

And copy script bin/satellite_checker.rb to /home/cf-satellite/ for examle (don't forget to change name of satellite to another)

add supervisor config:
```
[program:cf_satellite]
directory=/home/cf-satellite
command=/home/cf-satellite/satellite_checker.rb
user=cf-satellite
autostart=true
autorestart=true
```

and restart supervisor.
After it add new satellite in web and add it to servers.