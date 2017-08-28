## Starter Guide

To install the RabbitMQ server, follow the instruction provided in the [Downloading and Installing RabbitMQ Guide](https://www.rabbitmq.com/download.html).

### Installation

#### Composer
Add the following to `composer.jon` file:
```
{
    "require": {
        "vinelab/bowler"
    }
}
```

### Configuration

In order to configure rabbitmq `host`, `port`, `username` and `password`, add the following inside the connections array in `config/queue.php` file:

```php
'rabbitmq' => [
            'host' => 'host',
            'port' => 'port',
            'username' => 'username',
            'password' => 'password',
        ],
```

And register the service provider by adding `Vinelab\Bowler\BowlerServiceProvider::class` to the providers array in `config/app`. And add `'Registrator' => Vinelab\Bowler\Facades\Registrator::class`, to the aliases array in `config/app`.

### Usage

Now that everything is set up:
1. Run the RabbitMQ server
2. Run the Consumer queue
3. Use a Producer to send a message from your application.

#### Consumer
From your CLI:
* Create a simple consumer like so:

`php artisan bowler:make:queue MyQueue`

* Consume messages sent to the consumer:

`php artisan bowler:consume MyQueue`

* Handle the received messages in the generated `App\Messaging\Handlers\MyQueueHandler.php` file's `handler` method

#### Producer

##### Traditional
```php

public function handle()
{
   $connection = new Vinelab\Bowler\Connection()
   $producer = new Vinelab\Bowler\Producer($connection);

   $producer->setup('MyQueue');
   $producer->send(json_encode($this->data));
}
```

##### DI
```php
public function handle(Producer $producer)
{
   $producer->setup('MyQueue');
   $producer->send(json_encode($this->data));
}
```

In this example we setup a `fanout` type queue.

We encourage you to educate yourself about messaging queues basics by going through the documentation and [tutorials](https://www.rabbitmq.com/getstarted.html) provided by RabbitMQ.

Important concepts:
- Queue types
- Exchange
- Delivery Mode
- Durable