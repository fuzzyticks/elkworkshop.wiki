### ELK Workshop

**Target Audience :** Whoever wants to learn about ELK in general.  
**Takeaway:** In the end attendees will know how ELK operates and should be able to setup/manage own ELK cluster.  
**Workshop cover:** Intro to all three components (ELK), how to setup your own ELK setup and how to analyze data using ELK.  

### Agenda

**How to use Elasticsearch: (30 mins) [Practice along as we go]**

* Briefly explaining about Elastic and Search.
* Trying out various search queries (Using MySQL query analogy for quick learning, but not necessary).
* Understanding template and mappings.
* Cluster operations and management.
* Some practice questions.

**How to use Kibana: (25 mins) [Practice along as we go]**
* How to create search queries, visualizations and dashboards.
* Some practice questions.

**How to work with Logstash: (25 mins) [Practice along as we go]**

* 3 blocks, Input, Filter, Output. Using bash analogy.
* Trying out at-least 3 different combination of plugins.
* Understanding filters, grok, mutate, etc.
* Read from kafka and Push to Elastic.
* Some practice questions.

**Q&A (10 mins)**

***

**_Please be ready with following in your working environment before joining us for this workshop._**

**Requirements for this workshop -:  **
Need following in your working environment (laptop / remote desktop)  

```  
# Is your JAVA_HOME is set? If not then please install and set it.
~]$ echo $JAVA_HOME
/export/apps/jdk/JDK-1_8_0_121
```

**Elasticsearch, Logstash and Kibana download links -:**

Like any other general purpose network based services.  
ELK can also be setup on single host and can very well be used for small use cases from single host itself.  
It can be scaled to hundred or thousands of hosts.  
 
```
# Let's have ELK workspace in your home
mkdir ~/elk-workshop;
cd ~/elk-workshop

# Download Logstash
curl -O https://artifacts.elastic.co/downloads/logstash/logstash-5.6.8.tar.gz

# Download Elasticsearch
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.0.tar.gz

# Download Kibana (For Mac / Linux, Pick respectively)
curl -O https://artifacts.elastic.co/downloads/kibana/kibana-5.6.8-linux-x86_64.tar.gz
curl -O https://artifacts.elastic.co/downloads/kibana/kibana-5.6.8-darwin-x86_64.tar.gz

# Decompress these packages.
tar xzf logstash-5.5.1.tar.gz
tar xzf elasticsearch-5.6.0.tar.gz

# (For kibana, pick respectively)
tar xzf kibana-5.6.8-linux-x86_64.tar.gz
tar xzf kibana-5.6.8-darwin-x86_64.tar.gz

# Rename folders just for ease
mv logstash-5.6.8 logstash
mv elasticsearch-5.6.8 elasticsearch

mv kibana-5.6.8-linux-x86_64 kibana
mv kibana-5.6.8-darwin-x86_64 kibana

## Uncompressed it And run it
./elasticsearch/bin/elasticsearch
./kibana/bin/kibana
 
## Access your kibana
http://localhost:5601
 
# kibana will be bind to localhost, If you are running it remotely, please mention your hostname or 0.0.0.0 to listen on all available address.
# Change it in kibana/config/kibana.yml
[hchandwa@hchandwa-ld1 elk-workshop]$ cat kibana/config/kibana.yml | grep host
# Specifies the address to which the Kibana server will bind. IP addresses and host names are both valid values.
# The default is 'localhost', which usually means remote machines will not be able to connect.
server.host: "localhost"


## Logstash we will start later.
 
## Sample data for practice, provided by elastic
curl -O https://download.elastic.co/demos/kibana/gettingstarted/shakespeare_6.0.json
curl -O https://download.elastic.co/demos/kibana/gettingstarted/accounts.zip
curl -O https://download.elastic.co/demos/kibana/gettingstarted/logs.jsonl.gz
 
unzip accounts.zip
gunzip logs.jsonl.gz

## Before Loading this data, lets define default template, Simply copy-paste, Run it in kibana (Dev Tools, console)
## This template will ensure only one primary shard and zero replica shard will be created on any new index creation. Just for the sake of testing on one host.
 
# Run this in kibana dev console
PUT _template/default
{
  "order": 0,
  "template": "*",
  "settings": {
    "index": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}


# Run these from folder where you have kept sample data, @<file> represent to data file present to local working path.

curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/bank/account/_bulk?pretty' --data-binary @accounts.json
curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/shakespeare/doc/_bulk?pretty' --data-binary @shakespeare_6.0.json
curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/_bulk?pretty' --data-binary @logs.jsonl

```

![ELK stack](https://cdn-images-1.medium.com/max/1600/1*MQgFKnVjD0epbElQfxiF8Q.png)