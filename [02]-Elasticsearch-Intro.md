Elasticsearch Intro

![ELK stack](https://cdn-images-1.medium.com/max/1600/1*MQgFKnVjD0epbElQfxiF8Q.png)
```
   
  
 ______________________________________________________________
< People says MySQL is easy-peasy lemon squeezy , Can I Elastic >
 ---------------------------------------------------------------
   \
    \
     \  .--.
       |o_o |
       |:_/ |
      //   \ \
     (|     | )
    /'\_   _/`\
    \___)=(___/
```

Built on top of Apache Lucene is a full-text search library in Java which makes it easy to add search functionality to an application or website. Lucene is able to achieve fast search responses because, instead of searching the text directly, it searches an index instead.  
  
This would be the equivalent of retrieving pages in a book related to a keyword by searching the index at the back of a book, as opposed to searching the words in each page of the book.  
  
This type of index is called an inverted index, because it inverts a page-centric data structure (page->words) 
to a keyword-centric data structure (word->pages).  
  
  
Sample image explaning the flow -:  
![InvertedIndex](https://i.stack.imgur.com/5yyY2.png)
Image source -: https://stackoverflow.com/questions/47003336/need-elasticsearch-index-sharding-explanation  
  
  
Shards, Primary and Replica. [An index with two primary shards and one replica can scale out across four nodes]  
![Shards](https://www.elastic.co/guide/en/elasticsearch/guide/current/images/elas_4403.png)  
   
Lucene is complex and Elasticsearch hides all of that, it provides a very simple RESTful interface to deal with.
  
But Elasticsearch is much more than just Lucene, basically much more than "just" full text search.
* Distributed real-time document store, every field is indexed and searchable.
* Distributed search, real-time analytics, scalable, fault-tolerant etc.
* Automatic sharding, re-balancing shards, etc.
* JSON for serialization (Query, results). Bit difficult to read/write compare to SQL. But Dev Tools in Kibana can help.
* Docs can be indexed directly (with mapping or without mapping).
* It version all changes. Insert, update, delete etc. Very well explained at https://www.elastic.co/blog/elasticsearch-versioning-support Etc etc....

```
 ___________________________________________
/ How to do similar stuff in Elastic, as we \
\ do in MySQL. ¯\_(ツ)_/¯                   /
 -------------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

Understanding Elastic, A MySQL way (somewhat)
"So Let’s Just Elastic the MySQL out of it (smile)"

Note-: Both MySQL and Elastic have completely different use cases and purposes, comparing these for live environments is a bad analogy and will led to incorrect assumptions.

Mapping types will be completely removed in Elasticsearch 7.0.0. [ https://www.elastic.co/guide/en/elasticsearch/reference/5.6/removal-of-types.html ]

We are using MySQL analogy only for learning purpose.

```
URI String (Comparing using MySQL analogy)  
Elasticsearch Request URI  
  
GET|POST /linkedin/employee/1 {some json}
    Request types. (GET / POST / PUT / DELETE / HEAD ...)
    ‘linkedin’ → Index name, It’s like database name in MySQL.
    ‘employee’ → Document type name, It’s like table name in MySQL.
    ‘1’ → The ID of employee (OR document ID), If you provide good, otherwise Elastic will automatically assign.
In GET you will get JSON in return, in POST provide some JSON.
```  
<table>
  <tr>
    <th>Action</th>
    <th>MySQL</th>
    <th>Elasticsearch</th>
  </tr>
  <tr>
    <td>Create database / index</td>
    <td>create database linkedin</td>
    <td>PUT /linkedin</td>
  </tr>
  <tr>
    <td>Define table / document type</td>
    <td><br>use linkedin;<br>Create table employee id INT(5) Auto_Increment, name VARCHAR(20), ...</td>
    <td>

```
//Creating index and Defining mapping together.  

DELETE /linkedin

PUT /linkedin
{
    "mappings": {
        "employee": {
            "properties": {
                "name": {
                    "type": "text"
                },
                "add": {
                    "type": "text"
                },
                "dob": {
                    "type": "date",
                    "format": "yyyy/MM/dd HH:mm:ss"
                }
            }
        }
    }
}

GET linkedin/_mapping/

**another example**

PUT msft
{
  "mappings": {
    "employee": {
      "properties": {
        "name": { "type": "text" },
        "add": { "type": "keyword" },
        "email": { "type": "keyword" }
      }
    },
    "department": {
      "properties": {
        "name": { "type": "text"},
        "type": { "type": "text"},
        "head": { "type": "text"}
      }
    }
  }
}
```
   </td>
  </tr>
  <tr>
    <td>insert record / index document</td>
    <td><br>use linkedin;<br>Create table employee id INT(5) Auto_Increment, name VARCHAR(20), ...</td>
    <td>

```
//(schema is not required, but in case if require, then use mapping). 
 
POST /linkedin/employee/1
{
  "name": "yoda",
  "add" : "milkyway",
  "dob" : "1111/11/11 11:11:11"
}
 
POST /linkedin/employee/2
{
  "name": "darth",
  "add" : "galaxy",
  "dob" : "2222/11/11 11:11:11"
}
 
POST /linkedin/employee/3
{
  "name": "obi-wan",
  "add" : "mars",
  "dob" : "3333/11/11 11:11:11"
}

//Re-inserting same record for same id, will result in error in MySQL,<br> 
//but Elastic maintains version for inset for same id.
```
   </td>
  </tr>
  <tr>
    <td>Select record / Get document</td>
    <td>
(do not do *, if num of records are high, you will get all in one shoot, use limit)<br>
Select * from employee<br>
Select * from employee limit 10<br>
Select * from employee WHERE id BETWEEN 1 and 100 .....<br> 
    </td>
    <td>

```
//(by default 10 records, if want less/more, use ?size=5). 
 
GET /linkedin/employee/_search
 
GET /bank/account/_search
 
GET /shakespeare/_search?size=50
 
GET /shakespeare/_search?size=5&from=10
 
GET shakespeare/_search/?size=2
{
  "query" : {
    "match": {
      "speaker": "KING HENRY IV" }
  }
}
```
   </td>
  </tr>
  <tr>
    <td>Update record / document</td>
    <td>
update employee SET name=”darth” where id = 1<br>
    </td>
    <td>

```
POST linkedin/employee/1/_update
{
  "doc": {"name":"darth"}
}
 
GET linkedin/employee/1

//https://www.elastic.co/guide/en/elasticsearch/reference/5.6/docs-update-by-query.html
```
  </td>
  </tr>
  <tr>
    <td>Delete record / document</td>
    <td>
Delete from linkedin where id=1
    </td>
    <td>

```
// Direct delete document based on id number

DELETE /linkedin/employee/1
 
// OR query based on some match
 
POST linkedin/_delete_by_query
{
  "query": {
    "match": {
      "name": "darth"
    }
  }
}
 
// OR, using query based on term
 
POST linkedin/_delete_by_query
{
  "query": {
    "term": {
      "name": {
        "value": "darth"
      }
    }
  }
}
 
//OR query with range
 
POST bank/_delete_by_query
{
  "query": {
    "range" : {
        "age" : {
           "gte" : 60
        }
    }
  }
}

//https://www.elastic.co/guide/en/elasticsearch/reference/5.6/docs-delete-by-query.html
```
  </td>
  </tr>
  <tr>
    <td>Aggregation</td>
    <td>
Select city, gender, AVG(age) from census.people GroupBy city, gender, age;<br>
    </td>
    <td>

```
// Group by gender and get avg age of both.
POST bank/_search
{
  "aggregations": {
    "by_gender": {
      "terms": {
        "field": "gender.keyword"
      },
      "aggregations": {
        "average_age": {
          "avg": {
            "field": "age"
          }
        }
      }
    }
  }
}

//Why chosen gender.keyword and not gender .... ? analysed and not_analysed
//In Detail -: https://www.elastic.co/blog/strings-are-dead-long-live-strings
//More about Aggregation -: 
//https://www.elastic.co/guide/en/elasticsearch/reference/5.6/search-aggregations.html
```
   </td>
  </tr>
  <tr>
    <td>Aggregation</td>
    <td>
Select city, gender, AVG(age) from census.people GroupBy city, gender, age;<br>
    </td>
    <td>

```
// Group by gender and get avg age of both.
POST bank/_search
{
  "aggregations": {
    "by_gender": {
      "terms": {
        "field": "gender.keyword"
      },
      "aggregations": {
        "average_age": {
          "avg": {
            "field": "age"
          }
        }
      }
    }
  }
}

//Why chosen gender.keyword and not gender .... ? analysed and not_analysed
//In Detail -: https://www.elastic.co/blog/strings-are-dead-long-live-strings
```
   </td>
  </tr>
  <tr>
  <td>More on Template</td>
    <td colspan=2>

```
// Mappings will be completely removed by Elasticsearch 7
PUT _template/default
{
  "order": 0,
  "template": "*",
  "settings": {
    "index": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "translog": {
        "flush_threshold_size": "1gb",
        "durability": "async",
        "sync_interval": "90s"
      },
      "refresh_interval": "90s",
        "merge": {
          "scheduler": {
            "max_thread_count" : "1"
          }
        }
    }
  }
}

// Defining template Specific to some types of index, Live sample
 
PUT _template/englabs
{
  "order": 1,
  "template": "englabs_*",
  "settings": {
    "index": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "translog": {
        "flush_threshold_size": "1gb",
        "durability": "async",
        "sync_interval": "90s"
      },
      "refresh_interval": "90s",
        "merge": {
          "scheduler": {
            "max_thread_count" : "1"
          }
        }
    }
  },
  "mappings": {
      "_default_": {
          "_all": { "enabled": false },
          "_source": { "enabled": true },
          "date_detection": "true",
          "dynamic_templates": [{
                "strings": {
                  "mapping": {
                    "ignore_above": 256,
                    "type": "keyword"
                  },
                  "match_mapping_type": "string",
                  "match": "*"
                }
              }, {
                "boolean_fields" : {
                  "mapping" : {
                    "type" : "boolean"
                  },
                  "match_mapping_type" : "boolean",
                  "match" : "*"
                }
              }, {
                  "double_fields" : {
                    "mapping" : {
                      "type" : "double"
                    },
                    "match_mapping_type" : "double",
                    "match" : "*"
                  }
              }, {
                "long_fields" : {
                  "mapping" : {
                    "type" : "long"
                  },
                  "match_mapping_type" : "long",
                  "match" : "*"
                }
              }, {
                "date_fields" : {
                  "mapping" : {
                    "type" : "date"
                  },
                  "match_mapping_type" : "date",
                  "match" : "*"
                }
              }
          ],
          "properties": {
              "@timestamp": {
                  "type": "date",
                  "format": "strict_date_optional_time||epoch_millis"
              },
              "logstash_node" : { "type" : "keyword", "index" : "true" },
              "exception" : {
                  "properties" : {
                      "stacktrace" : {
                          "type" : "keyword",
                          "ignore_above" : 1024
                      }
                  }
              }
          }
      }
  }
}
```
   </td>
  </tr>
 <tr>
 <td>More on Search</td>
 <td colspan=2>

```
GET shakespeare/_count
{
  "query" : {
    "match": {
      "speaker": "KING HENRY IV" }
  }
}

GET /_search
{
  "query": {
    "multi_match" : {
      "query":    "this is a test",
      "fields": [ "subject", "message" ]
    }
  }
}

GET linkedin/employee/_search
{
   "query": {
       "regexp":{
           "firstname": “dar.*”
       }
   }
}

// Get All folks records, where state is DC and age is greater then 30
 
GET bank/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "state": "DC" } }
      ],
      "filter": {
        "range": {"age": {"gt":30} }
      }
    }
  }
}
 
//https://www.elastic.co/guide/en/elasticsearch/reference/5.6/query-filter-context.htm
//https://www.elastic.co/guide/en/elasticsearch/reference/5.6/query-dsl-range-query.html

GET /linkedin/_stats

GET /linkedin/employee/_mget
{
  "ids":[2,3]
}

// By default search do not give version info, 

GET linkedin/employee/_search
{
  "version": true
}

```
 </td>
 </tr>
</table><br>

```                                                       ____________________________________
                                                      / Cow seem have eaten its own brain, \
                                                      \ after these elastic learning       /
                                                       ------------------------------------
 _______________________________________                \
/ Seem like I can beat google in search \                \
\ domain now using elastic.             /                 .--.
 ---------------------------------------                 |o_o |
        \   ^__^                                         |:_/ |
         \  (oo)\_______                                //   \ \
            (__)\       )\/\                           (|     | )
                ||----w |                              /'\_   _/`\
                ||     ||                              \___)=(___/
```

### Elastic Operations

**About ES**

```
GET /
{
  "name": "36VG_sH",
  "cluster_name": "elasticsearch",
  "cluster_uuid": "BCU784ahTBi-dR0dcbfEhw",
  "version": {
    "number": "5.6.8",
    "build_hash": "688ecce",
    "build_date": "2018-02-16T16:46:30.010Z",
    "build_snapshot": false,
    "lucene_version": "6.6.1"
  },
  "tagline": "You Know, for Search"
}
```

<hr>

**Cluster health**

```
GET _cluster/health
{
  "cluster_name": "elasticsearch",
  "status": "yellow",
  "timed_out": false,
  "number_of_nodes": 1,
  "number_of_data_nodes": 1,
  "active_primary_shards": 1,
  "active_shards": 1,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 1,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 50
}
```

**cat api's**

```
GET /_cat/master?v
 
id                     host      ip        node
36VG_sHHSpGzsSysrpIH2w 127.0.0.1 127.0.0.1 36VG_sH
```

<hr>

```
GET _cat/nodes?v
 
ip        heap.percent ram.percent cpu load_1m load_5m load_15m node.role master name
127.0.0.1            9          96  20    2.77                  mdi       *      36VG_sH
```

<hr>

```
GET _cat/allocation?v

shards disk.indices disk.used disk.avail disk.total disk.percent host      ip        node
     1        3.2kb   144.3gb     89.1gb    233.5gb           61 127.0.0.1 127.0.0.1 36VG_sH
```

<hr>

```
GET _cat/count?v
 
epoch      timestamp count
1532850593 13:19:53  1
```

<hr>

```
GET _cat/indices?v
 
health status index               uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   bank                m403Ml4SQYOMdZtWNaiuaQ   5   1       1000            0    650.8kb        650.8kb
yellow open   logstash-2015.05.20 VRfgnL1iQbe2ysIKVOy63g   5   1       4750            0     33.1mb         33.1mb
yellow open   logstash-2015.05.19 kcByZZc3Teyal0SiWJtOxA   5   1       4624            0     31.7mb         31.7mb
yellow open   shakespeare         EKGiVT5vRSi0TxsL_Flq9A   5   1     111395            0     30.1mb         30.1mb
yellow open   .kibana             7vDn7-OtRNij6nsqqS6C2w   1   1          1            0      3.2kb          3.2kb
yellow open   logstash-2015.05.18 cVo_xtA3QmKEzwO1Ofps9Q   5   1       4631            0     32.5mb         32.5mb
```

<hr>

```
GET _cat/recovery?help
 
index                  | i,idx | index name                      
shard                  | s,sh  | shard name                      
time                   | t,ti  | recovery time                   
type                   | ty    | recovery type                   
stage                  | st    | recovery stage                  
source_host            | shost | source host                     
source_node            | snode | source node name                
target_host            | thost | target host                     
target_node            | tnode | target node name                
repository             | rep   | repository                      
snapshot               | snap  | snapshot                        
files                  | f     | number of files to recover      
files_recovered        | fr    | files recovered                 
files_percent          | fp    | percent of files recovered      
files_total            | tf    | total number of files           
bytes                  | b     | number of bytes to recover      
bytes_recovered        | br    | bytes recovered                 
bytes_percent          | bp    | percent of bytes recovered      
bytes_total            | tb    | total number of bytes           
translog_ops           | to    | number of translog ops to recover
translog_ops_recovered | tor   | translog ops recovered          
translog_ops_percent   | top   | percent of translog ops recovered
```

<hr>

**Specific Headers**

```
GET /_cat/nodes?v&h=ip,port,heapPercent,name
 
 
ip        port heapPercent name
127.0.0.1 9300          51 t08e8cc
```

```
_________________________________________
/ Elasticsarch ease down the search part  \
| of your app stack, It hides the         |
| operational complexity but you must     |
| understand the data, improve relevance, |
| index optimization and scale up/down as |
\ an when needed.And there is lot more.   /              _______________________________________________
 -----------------------------------------              / You fool tux, people are making more money    \
   \                                                    | with my organic shit then this one, I         |
    \                                                   | can chew and shit more then your elastic      |
        .--.                                            \ can handle....                                /
       |o_o |                                            -----------------------------------------------
       |:_/ |                                               \   ^__^
      //   \ \                                               \  (oo)\_______
     (|     | )                                                 (__)\       )\/\
    /'\_   _/`\                                                     ||----w |
    \___)=(___/                                                     ||     ||
```

### Elastic Practice Questions

```
____________________________
< now let's do some action.. >
 ----------------------------
       \   ,__,
        \  (oo)____
           (__)    )\
              ||--|| *
```

* Q. Search all docs from all logstash indexes, where "response" is "404"
* Q. Print only these headers of "GET _cat/recovery", [index, source_host, index, files_total, files_percent]
* Q. Search records in bank index where account balance is more then 30000
* Q. Create Index with 2 primary shard and 1 replica, look for elastic documentation. [Check how to set indices settings]
* Q. Show indices in sorted order of header store.size. [Hint _cat/indices]

```
Q. Search all docs from all logstash indexes, where "response" is "404"
  
GET logstash-2015*/_search
{
  "query": {
    "match": {
      "response": "404"
    }
  }
}
  
  
Q. Print only these headers of "GET _cat/recovery", [index, source_host, files_total, files_percent]
  
GET _cat/recovery?h=i,shost,tf,fp
  
  
Q. Search records in bank index where account balance is more then 30000 and less then 40000
  
GET bank/_search
{
  "query": {
    "range": {
      "balance": {
        "gte": 30000,
        "lte": 40000
      }
    }
  }
}
  
Q. Create Index with 3 primary shard and 1 replica, look for elastic documentation. [Check how to set indices settings]
  
PUT textindex
{
  "settings": {
    "index": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}
  
Q. Show indices in sorted order of header store.size. [Hint _cat/indices]
  
[Default sort is ascending]
GET _cat/indices?v&h=i,dc,ss&&s=ss:desc
```