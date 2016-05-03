For our front-end we will use PouchDB, because it has excellent browser compatibility. Also, we have no control on the data that AT is using in it's API, so it can be changed any moment and it's better to store whole documents.

If you would like to know back-story, you can read my previous posts on issues. 

[First post](https://github.com/iuv-dev/routeapp/issues/10) [Second post](https://github.com/iuv-dev/routeapp/issues/12)

Of course, the best source of learning is [PouchDB official website](https://pouchdb.com/)

By 4th of May I figured out how to create a DB, write, retrieve and make a simple query. Here is [first guide](https://github.com/iuv-dev/routeapp/wiki/PouchDB-basic-guide-and-example) about basics.  

Now we are working on how to access a certain value from query (not the entire document like I did), make a complex query, how should AngularJS and PouchDB work together and also how should we read a comma delimited file in our application. Also, we should understand promises to use PouchDB(it's recommended). Please, read [article about promises](https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html) from a PouchDB contributor.