##General
For our front-end we will use PouchDB, because it has excellent browser compatibility. Also, we have no control on the data that AT is using in it's API, so it can be changed any moment and it's better to store whole documents.

##Backstory
If you would like to know back-story, you can read my previous posts on issues. 

[First post](https://github.com/iuv-dev/routeapp/issues/10) [Second post](https://github.com/iuv-dev/routeapp/issues/12)

##Where to learn about PouchDB
Of course, the best source of learning is [PouchDB official website](https://pouchdb.com/)

##How are we going to use it in our project

We are going to store permanently data about routes and stops location in our database ([This](https://github.com/iuv-dev/routeapp/wiki/How-to-make-a-prebuilt-PouchDB-database) is how it gonna be made). Data about trip_id and stop_sequence will be queried from AT API.

##What has been done

By 4th of May I figured out how to create a DB, write, retrieve and make a simple query. Here is [first guide](https://github.com/iuv-dev/routeapp/wiki/PouchDB-basic-guide-and-example) about basics.  

Now we are working on how to access a certain value from query (not the entire document like I did), make a complex query, how should AngularJS and PouchDB work together and also how should we read a comma delimited file in our application. Also, we should understand promises to use PouchDB(it's recommended). Please, read [article about promises](https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html) from a PouchDB contributor.

6th of May: working on how to make a pre-built database - guide [here](https://pouchdb.com/2016/04/28/prebuilt-databases-with-pouchdb.html). We choose number 2 as we are making just a web-app for now. Let's leave hybrid for later.