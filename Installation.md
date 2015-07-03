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
mkdir /home/captainfailure && chown captainfailure:captainfailure /home/captainfailure && chmod 750 /home/captainfailure
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
source /home/captainfailure/.rvm/scripts/rvm
echo 'source /home/captainfailure/.rvm/scripts/rvm' >> ~/.bashrc
rvm install 2.2.2
```

