**Logstash intro**

The Logstash event processing pipeline coordinates the execution of {
inputs} → {filters} → {outputs} 

Logstash configuration has only three blocks, Input, Filter and Output. 
{ Think it like bash one liners ¯\_(ツ)_/¯ }

* {input} Configure the source here, file, command, pipe, http, tcp, mysql etc etc …..
* {filter} Apply filter to input, use plugins and modify the input or add fields or remove fields, add metrics, format the text using grok,... etc
* {output} Send to destination, like elasticsearch, file, pipe, command, http, tcp, etc etc…..

Reads conf files in lexicographical order, Applies in same order.
Logstash comes with lots of easy to configure plugins to read, write to various kind of service, sources


Source -: https://www.elastic.co/guide/en/logstash/5.6/index.html

***

**Quickly test logstash run**

```
# Just create a blank config ", later we will discuss more
~] cat testconfig
input {
}
 
filter {
}
 
output {
}
 
# Always Check config before running logstash, using -t
~] ./logstash/bin/logstash -t -f testconfig
 
# Run Logstash, We will create configs soon
~] ./logstash/bin/logstash -f testconfig
 
# logstash stats
~] curl http://localhost:9600/_node/stats | python -m "json.tools
```

**Quick Kafka single instance setup for testing.**

```
# Download kafka
curl -O http://www-eu.apache.org/dist/kafka/1.1.0/kafka_2.11-1.1.0.tgz
tar xzf kafka_2.11-1.1.0.tgz
cd kafka_2.11-1.1.0
 
# Kafka uses ZooKeeper so you need to first start a ZooKeeper server if you don't already have one. You can use the convenience script packaged with kafka to get a quick-and-dirty single-node ZooKeeper instance.
~] bin/zookeeper-server-start.sh config/zookeeper.properties
 
# Now start the Kafka server
~] bin/kafka-server-start.sh config/server.properties
 
# Let's create a topic named "test" with a single partition and only one replica:
~] bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
 
# We can now see that topic if we run the list topic command:
~] bin/kafka-topics.sh --list --zookeeper localhost:2181
test
 
# Alternatively, instead of manually creating topics you can also configure your brokers to auto-create topics when a non-existent topic is published to.
# Kafka comes with a command line client that will take input from a file or from standard input and send it out as messages to the Kafka cluster. By default, each line will be sent as a separate message.
# Run the producer and then type a few messages into the console to send to the server.
~] bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
 
Source -: https://kafka.apache.org/quickstart
```

***

**Using Logstash, Lets create some data pipeline's.**  
**File to File** -: Simply reading from one file and writing to another.

```
input {
  file { path => "/tmp/file1" }
}
 
output {
  file { path => "/tmp/file2" }
}
```

**Mutate filter example**  

```
input {
  file {
    path => "/tmp/file1"
    type => "file1"
  }
}
 
filter {
  mutate {
    copy => { "message" => "message1" }
  }
}
 
output {
   file { path => "/tmp/file2" }
}
```

```
__________________________________________
/ you smartux, I can do it simply like     \
| this in bash.                            |
\ "seq 10 20 | tee | /tmp/file1 /tmp/file2"|
 ------------------------------------------/
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

_________________________________________
/ Cow seem getting smarter and smarter, I \
\ need to do something here...            /
 -----------------------------------------
   \
    \
        .--.
       |o_o |
       |:_/ |
      //   \ \
     (|     | )
    /'\_   _/`\
    \___)=(___/
```

***

** Kafka to File **  

```
input {
  kafka {
      topics => ["test"]
  }
}
 
output {
  file {
    path => "/tmp/kafka"
  }
}
```

***

** Kafka to Elastic **

```
input {
  kafka {
      topics => ["test"]
  }
}
 
output {
  elasticsearch {
    hosts => ["localhost"]
  }
}
```

***

```
_________________________________________
/ We are thinking of data flow at scale   \
| here cow, its not just about files, its |
| about moving data from one source to    |
| another at ease, its not your dirty     |
\ tail, let me bash you tonight           /
 -----------------------------------------
   \
    \
        .--.
       |o_o |
       |:_/ |
      //   \ \
     (|     | )
    /'\_   _/`\
    \___)=(___/
 
 __________________________________________
/ 'Time is an illusion', not sure why      \
| someone said that, its too much for my   |
| small brain, let me continue chewing     |
\ and watch the time go by                 /
 ------------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

***

**Logstash practice questions**  

```
* Read from Elasticsearch and Output to CSV,  For hint check logstash docs, for help ["account_number","balance","firstname","lastname","age","gender","address","employer","email","city","state"]
* Read from one kafka topic and write to another topic and to a file as well.
* Read from elasticsarch bank index and mutate account field write back to "newbank" index.
```

```

**Tux & Cow Say "Thanks and Goodbye"**
_________________________________________
/ Thanks for getting bored and struggling \
\ during this workshop                    /
 -----------------------------------------
   \
    \
        .--.
       |o_o |
       |:_/ |
      //   \ \
     (|     | )
    /'\_   _/`\
    \___)=(___/
 
 
 _________________________________________
/ This penguin has been talking too much, \
| let me chew him along with my grass,    |
| penguin grass, you guys carry on and    |
\ enjoy rest of day                       /
 -----------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

```