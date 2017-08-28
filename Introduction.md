# Introduction

Messaging queues are essential for heavy communication load applications. Http offer a reliable request/response mechanism, but when talking scale and huge amounts of data, Http don't cut it. Although Http requests can be tweaked, by increasing timeouts, applying tolerance so that requests are retried multiple times with an exponentially increasing time window, but sometime it is not the best fit for the purpose.

Starting with the request/response mechanism, and not ending with loosing an important piece of data if your recipient wasn't reachable. An alternative, for heavy data exchange and a robust, send and forget, mechanism are certainly messaging queues following the AMQP protocol.

The messaging queue server you're looking for might be one of these: [RabbitMQ](https://www.rabbitmq.com), [StormMQ](http://stormmq.com), [HornetQ](http://hornetq.jboss.org), [ZeroMQ](http://zeromq.org), [Apache ActiveMQ](http://activemq.apache.org), [CloudAMQP](https://www.cloudamqp.com), among others.

References:
- [Publication](http://ieeexplore.ieee.org/abstract/document/4012603/)
- [Specification](https://www.rabbitmq.com/resources/specs/amqp0-9-1.pdf)
- [Presentations](http://www.hpts.ws/papers/2009/session5/das.pdf)
- [Presentations](http://www.hpts.ws/papers/2009/session5/das.pdf)