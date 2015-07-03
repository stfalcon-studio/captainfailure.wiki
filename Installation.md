# Install RabbitMQ

I recommend to use latest version, so get it from https://www.rabbitmq.com/download.html
After it add new user:

```rabbitmqctl add_user captainfailure coolpassword`
rabbitmqctl set_user_tags captainfailure administrator`
rabbitmqctl set_permissions -p / captainfailure ".*" ".*" ".*"```

