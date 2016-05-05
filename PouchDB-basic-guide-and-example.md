Let's start from the basics. 

**Basically, PouchDB is a .js file which you reference as any JavaScript file (you'll see it in my code)**

[Here](https://pouchdb.com/guides/documents.html) we can see how to put a document into database and
retrieve it.

Here I'm retrieving a JSON from AT API, put it into database,
 retrieve the document and alert. If you have received a response
from AT API before you should have noticed that there is no _rev
field. It was appended by PouchDB.   

##Sample code 1

###index.html

```
<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">
    <title>Title</title>

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js"></script>
    <script src="script/pouchdb-5.3.2.min.js"></script>
    <script src="script/script.js"></script>

</head>
<body>
</body>
</html>
```

###script.js

```
var db = new PouchDB('ATAPI');

(function($) {
    var url = "https://api.at.govt.nz/v1/gtfs/routes/routeId/91011-20160415132758_v40.14?api_key=b717e075-8dbb-4c38-8aa4-4ff2623e6ac0";

    $.ajax({
        type: 'GET',
        url: url,
        jsonp: "callback",
        jsonpCallback: 'fooCallBack',
        contentType: "application/json",
        dataType: 'jsonp',
        success: function(json) {
            var o = json.response[0];
            o._id = o.route_short_name;
            db.put(o);
            db.get('BIRK').then(function(doc) {
                alert(JSON.stringify(doc))
            });
        }
    });

})(jQuery);

function fooCallback(json) {

}
```
   
Now I want to try to write 3 files into my database and then try to query it using .AllDocs() method.
If you add all 3 routes into db you will be able to make a query on 1 of them. If you close your browser and
open it again, you will be still able to run a query without adding routes because they are already there.

If you open your browser 2nd, 3rd .... Nrd time and press add route button (choose number 3, because I execute 
query on it and show it's attributes on page) you will notice that value "rev" changes. "rev" is document version
and each time you overwrite it, it changes.

While I was debugging I had error number 409 "Update document conflict" because of that "rev" parameter. 

But well, I found soluton [here](https://github.com/pouchdb/pouchdb/issues/1691) (This is answer from PouchDB contributor)

I made **route_short_name** an **_id** which is equal to primary key (just for simpicity in my experimental code).

##Sample code 2

###index.html

```
<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">
    <title>Title</title>
    <link href="styles/styles.css" type="text/css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-1.10.2.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js"></script>
    <script src="script/pouchdb-5.3.2.min.js"></script>
    <script src="script/script.js"></script>

</head>
<body>

<div>
    <p id="route1">Route Information Here:</p>
    <p id="route2">Query executed:  </p>
    <a id="button">Add route 1</a>
    <a id="button2">Add route 2</a>
    <a id="button3">Add route 3</a>
    <a id="query">Query on _id='STH'</a>

</div>

</body>
</html>
```

###styles.css

```
#button {
    background: #1594e5;
    color: #fff;
    font-family: calibri;
    display: block;
    width: 180px;
    font-size: 24px;
    text-transform: uppercase;
    padding: 10px;
    text-align: center;
    margin: 20px auto;
    cursor: pointer;
}

#button2 {
    background: #ff80ff;
    color: #fff;
    font-family: calibri;
    display: block;
    width: 180px;
    font-size: 24px;
    text-transform: uppercase;
    padding: 10px;
    text-align: center;
    margin: 20px auto;
    cursor: pointer;
}

#button3 {
    background: #ff751a;
    color: #fff;
    font-family: calibri;
    display: block;
    width: 180px;
    font-size: 24px;
    text-transform: uppercase;
    padding: 10px;
    text-align: center;
    margin: 20px auto;
    cursor: pointer;
}

#query {
    background: #00cc00;
    color: #fff;
    font-family: calibri;
    display: block;
    width: 180px;
    font-size: 14px;
    text-transform: uppercase;
    padding: 10px;
    text-align: center;
    margin: 20px auto;
    cursor: pointer;
}

#route1 {
    border : solid ;
    border-color: #1594e5;
    background-color: aliceblue;
}

#route2 {
    border: solid ;
    border-color: chartreuse;
    background-color: azure;
```

###script.js

```
var db = new PouchDB("ATAPI");
window.onload = function () {
    var button = document.getElementById("button");
    var button2 = document.getElementById("button2");
    var button3 = document.getElementById("button3");
    var route1 = document.getElementById("route1");
    var route2 = document.getElementById("route2");
    var queryButton = document.getElementById("query");
    var APIkey =  '?api_key=b717e075-8dbb-4c38-8aa4-4ff2623e6ac0';



    button.onclick = function () {

        var routeID = '71601-20160401093614_v39.20'; 

        var url = 'https://api.at.govt.nz/v1/gtfs/routes/routeId/' + routeID + APIkey;

        (function ($) {
            $.ajax({
                type: 'GET',
                url: url,
                jsonp: "callback",
                jsonpCallback: 'fooCallBack',
                contentType: "application/json",
                dataType: 'jsonp',
                success: function (json) {
                    var o = json.response[0];
                    o._id = o.route_short_name;
                    db.put(o).catch(function (err) {
                        if (err.status == 409) {
                            return db.get(o._id).then(function (origDoc) {
                                    o._rev = origDoc._rev;
                                    return db.put(o);

                                }
                            )
                        }
                    });

                    db.get(o._id).then(function (doc) {
                        $("#route1").append(JSON.stringify(doc.route_long_name));
                    }).catch(function (err) {
                            console.log(err)
                        }
                    );


                }
            });

        })(jQuery);

    }
        
        button2.onclick = function () {

            var routeID = '98012-20160415132758_v40.14';

            var url = 'https://api.at.govt.nz/v1/gtfs/routes/routeId/' + routeID + APIkey;

            (function ($) {
                $.ajax({
                    type: 'GET',
                    url: url,
                    jsonp: "callback",
                    jsonpCallback: 'fooCallBack',
                    contentType: "application/json",
                    dataType: 'jsonp',
                    success: function (json) {
                        var o = json.response[0];
                        o._id = o.route_short_name;
                        db.put(o).catch(function (err) {
                            if (err.status == 409) {
                                return db.get(o._id).then(function (origDoc) {
                                        o._rev = origDoc._rev;
                                        return db.put(o);

                                    }
                                )
                            }
                        });

                        db.get(o._id).then(function (doc) {
                            $("#route1").append(JSON.stringify(doc.route_long_name));
                        }).catch(function (err) {
                                console.log(err)
                            }
                        );


                    }
                });

            })(jQuery);
        }

            button3.onclick = function () {

                var routeID = '20163-20160401093614_v39.20';

                var url = 'https://api.at.govt.nz/v1/gtfs/routes/routeId/' + routeID + APIkey;

                (function ($) {
                    $.ajax({
                        type: 'GET',
                        url: url,
                        jsonp: "callback",
                        jsonpCallback: 'fooCallBack',
                        contentType: "application/json",
                        dataType: 'jsonp',
                        success:
                            function(json) {
                                var o = json.response[0];
                                o._id = o.route_short_name;
                                db.put(o).catch(function (err) {
                                    if (err.status == 409) {
                                        return db.get(o._id).then(function (origDoc) {
                                                o._rev = origDoc._rev;
                                                return db.put(o);

                                            }
                                        )
                                    }
                                });

                                db.get(o._id).then(function (doc) {
                                    $("#route1").append(JSON.stringify(doc.route_long_name));
                                }).catch(function (err) {
                                        console.log(err)
                                    }
                                );


                            }
                    });

                })(jQuery);
    };

    queryButton.onclick = function() {
        db.allDocs({
            include_docs: true,
            key: 'STH'
        }).then(function (result) {
            $("#route2").append(JSON.stringify(result.rows));
            //$("#route2").append(JSON.stringify(result.rows[0].doc.route_id)); //retrieving route_id value
        }).catch(function (err) {
            console.log(err);
        });
    };
};
```

You can download sample code 2 [here](https://drive.google.com/file/d/0BxyyS-Vvll6NZ0U2TzBVVDdQUjQ/view?usp=sharing)