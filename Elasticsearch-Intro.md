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
```PUT /linkedin  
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
}```  

GET linkedin/_mapping/   

**another example**  
```PUT msft  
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
}  ```
  </td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
