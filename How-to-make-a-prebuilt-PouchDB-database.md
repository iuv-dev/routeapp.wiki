**WARNING**: too much of a hassle to make it.

Making a prebuilt database would happen only once before we'll release the app. 

How to make it explained [here.](https://pouchdb.com/2016/04/28/prebuilt-databases-with-pouchdb.html)

Our choice is number 2 for now, let's leave hybrid app for later. 

First of all, we need a CouchDB or PouchDB server running. [Get it from here.](http://couchdb.apache.org/) Then we'll create a database from which we'll replicate.

[How to get started.](http://docs.couchdb.org/en/1.6.1/intro/tour.html) As you can see, you have to use cURL, [Get it from here](https://curl.haxx.se/dlwiz/?type=bin&os=Win64&flav=-&ver=*&cpu=x86_64) for 64-bit Windows. In your windows command-line do: `cd C:\path_where_you_installed_curl\` . Now you can use this tool, so follow the guide from CouchDB site.


It's not really easy to work with CouchDB. I don't want to post my bunch of JSONs using a cURL command line! I wanna try [couch.js](https://github.com/apache/couchdb-jquery-couch). As you see, to install dependencies, you have to use bower to do that. Let's [install bower!](http://bower.io/)



