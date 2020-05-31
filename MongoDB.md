## Introduction of MongoDB ##
* Non-relational database (NoSQL database): collections of data are not related with each other;
* Schema-free.Based database BSON(Binary JSON)
* Organized in gourp of documents -> collections
* Auto-Sharding in order to scale horizontally
* Simple query language. Rich, document-based queries: Query language (QL) refers to any computer programming language that requests and retrieves data from database and information systems by sending queries. 
* Open sources.

### MongoDB vs. RDBMS
* Collection vs. table
* Document vs. row
* Field vs. column
* Schema-less

### Command
### Create Database
use mydb //if mydb is presented, switch to mydb. otherwise, create db first and switch to it.
db //show the current db
show dbs //list all presented db, database does not contains document will not be listed
db.collectionName.insert({"key":"value"}) //insert data into database, notice that db represents the current db, like branch in git.
### Drop Database
use mydb
db.dropDatabase()

### Create Collection
use mydb
db.createCollection(name,<options>[opt])//for example: db.createCollection("myCollection"), create a collection, collection name should be a valid type: string.
db.collectionName.insert({"key":"value"}) //if collection existed, insert the document into the collection. Otherwise, create a new collection named collectionName and insert the document into it.
show collections

### Drop Collection
db.collectionName.drop();

### Insert Document
use school //create a datbase named school
db.students.insert({}) //create a collection named students; format inside the brasket is JSON, one brasket represent one document, for example: {"StudentNo":"1", "Name":"Max", "Age": 5}
db.students.insert([{},{},{}]) //insert mutiple documents

### Query Document
use school
db.students.find().pretty() //return all documents in the collection students
                            //pretty is to transform the display format into the JSON format
                            //MongoDB will create an unique id for each document if the id is not assgined
db.students.findOne() //Find first document in the database
db.students.find({"StudentNo":"2"}) //Find all the documents whose StudentNo is 2
                                    //The type must match the stored type, for example: "StudentNo":2 is wrong
db.students.find({"StudentNo":{$gt:"2"}})  //Find all documents whose StudentNo is greater than 2
db.students.find({"StudentNo":{$gte:"2"}}) //Find all documents whose StudentNo is greater than or equal to 2
db.students.find({"StudentNo":{$lt:"2"}}) //Find all documents whose StudentNo is less than 2
db.students.find({"StudentNo":{$lte:"2"}})//Find all documents whose StudentNo is less than or equal to 2
###





