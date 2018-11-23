## Introduction to MongoDB

MongoDB is one of the most popular databases, being classified as NoSQL. The idea behind was to design a database that combines the advantages provided by a relational database with the speed provided by an `in-memory` key–value type database. It is also one of the most popular open source projects - https://github.com/mongodb/mongo.

### 1. What does NoSQL mean?

This capricious word refers to a simple database that is not using classical tables for persisting and retrieving data. It's not a new term but it was brought to our attention only in the past couple years when big companies started using this types of databases more.

MongoDB uses the concept of `document`. Those documents are, in fact, the records that we save in the database. The documents are organized into collections. If we were to make an analogy, the collections would represent the tables from a relational database.

As we already said, MongoDB uses pairs of type key–value. The key is a uniquely identifiable property and the value is represented by the document we try to persist (save in the database). The format that MongoDB is using to represent the documents is JSON.

### 2. Installation

MongoDB can be downloaded [here](https://www.mongodb.com/download-center). The Windows distribution can be installed by following the wizard steps. If we want to install MongoDB on a linux machine (Ubuntu in our case) then the steps to follow can be found [here](https://docs.mongodb.com/master/tutorial/install-mongodb-on-ubuntu/).

### 3. Usage examples

**3.1 Starting the server**

In order to start the Mongo server we need to open a terminal and input the following commands:
```
cd :installation_path:/Server/:mongo_version:/lib
mongod
```
Now we should see the following line in the terminal:
```
[initandlisten] waiting for connections on port 27017
```
Thus the MongoDB service was successfully started.

**3.2 Creating a database in Mongo**

In order to create a new database we need to open a terminal and input the following commands:
```
cd :installation_path:/Server/:mongo_version:/lib
mongo
```
The output should look like this:
```
MongoDB shell version: 3.0.3
connecting to: test
```
This means that we are connected to the database called `test`. In order to create a new database we need to input the command:
```
use tribulit
```
Thus we have created the database called `tribulit`. In order to check what database we are currently performing operations on we can use the command:
```
db
```
The output should be the database that we have just created. We can also ask to see all the available databases by using the command:
```
show dbs
```
We can observe that the freshly created database (tribulit) does not appear in this list. In order for it to be a valid database and appear in the list we need to insert at least one document or create at least a collection. Otherwise Mongo will not remember this database.

**3.3 Creating a collection**

In order to create a collection (concept similar to a table from a relational database) we can use the command:
```
db.createCollection('user')
```
We have just created the collection `user`. We can now start inserting documents in this collection. As we have already stated, those documents can be considered analogous to records (or rows) from a relational database table. However, one of the differences is that in MongoDB the documents are not constrained to a rigid structure; they need to meet JSON standards but other than that the documents from the same collection can be completely different from each other. 

In order to insert documents in the collection we will use the following commands:
```
db.user.insert({_id:1, name:'tribulit', age: 1})
db.user.insert({name:'mongo', occupation:'nosql-db'})
```
If we want to query our collection we can use:
```
db.user.find()
```
We will get the following output:
```
{ "_id" : 1, "name" : "tribulit", "age" : 1 }
{ "_id" : ObjectId("56934f1187a153996aad61da"), "name" : "mongo", "occupation" : "nosql-db" }
```
"Pro" Tip: we can use the `pretty()` function in order to obtain a nice output:
```
db.user.find().pretty()
{
        "_id" : 1, 
        "name" : "tribulit", 
        "age" : 1 
}
{
        "_id" : ObjectId("56934f1187a153996aad61da"),
        "name" : "mongo",
        "occupation" : "nosql-db"
}
```
We must highlight a few aspects. First, we can observe that each command that we have presented follows a pattern. The language that we use to query Mongo is Javascript. When we have created a collection we used the function `createCollection(:collectionName)`. When we have inserted documents in a collection we used the function `insert(:document)` called on the object that represents the collection which we previously created. 

Second, we need to notice that when we have inserted the documents, they were specified as a valid JSON. In case we don't specify an id for a document, Mongo generates one, as it can be observed in the case of the second document. If an id was specified under the `_id` field then this will be used and Mongo will not generate another one. However, this id acts as a primary key and **must** be unique. If we try to insert two documents with the same id we will get an exception and the latter document will not be inserted:
```
db.user.insert({_id:1, name:'mongo', age: 2})
WriteResult({
        "nInserted" : 0,
        "writeError" : {
                "code" : 11000,
                "errmsg" : "E11000 duplicate key error index: tribulit.user.$_id_ dup key: { : 1.0 }"
        }
})
```
Moreover, as we can observe, the documents that we have inserted have a different structure. Each has a field that is not present in the other document! And this is perfectly normal and valid.

### 3. Graphical user interface for Mongo

If we don't necessarily want to interact with Mongo only through a terminal we have at our disposal a more user-friendly graphical interface: Robomongo. The program can be downloaded [here](https://robomongo.org/download).

After installation we need to connect to our local MongoDB server. When we first start Robomongo we will see something like:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/mongo-for-beginners/robomongo.jpg" alt="Robomongo initial">
</p>

We need to click on `Connect`. The following step looks like this:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/mongo-for-beginners/create.jpg" alt="Robomongo create">
</p>

Here we need to specify the host where our Mongo instance is installed (in our case localhost) and the port on which the server is running (the default port is 27017). We can verify those configurations by pressing the `Test` button. If Robomongo has successfully connected to MongoDB then the test will pass. We can also specify a name for the connection and save the configuration. Robomongo can also be used in order to connect to MongoDB instances running on remote servers but this requires more authentication and ssh configurations.

After we save the configuration we will have in the initial view a record with the name that we have specified, the host and the port. If we select it and click `Connect` we will be connected to our local MongoDB server. In order to see anything from the database we need to input the shortcut `Ctrl + E`. This takes us in the `explorer` mode. Here we can now see the freshly created database in the left pane. We can also have a look over the collections from that database:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/mongo-for-beginners/db_view.jpg" alt="Robomongo explorer">
</p>

We can observer the `user` collection that was recently created by us in this tutorial. A double-click on the collection will launch the `find()` command and all the documents from this collection will be displayed: 

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/mongo-for-beginners/users_view.jpg" alt="Robomongo users">
</p>

We can also have a look over all the fields of those documents, their assigned values and the types automatically inferred by MongoDB. In this view we can observe that behind the scenes, Robomongo launched the command:
```
db.getCollection('user').find({})
```
We can manually alter this command and execute any queries we want directly from Robomongo, taking advantage of a more user friendly interface. 

In this article some of the basic principles of MongoDB and NoSQL databases were presented as well as some basic queries and interactions with this database.






