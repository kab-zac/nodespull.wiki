When you run `node <rootFile>.js boot` in your terminal, your nodespull app automatically connects to a Docker MySQL database, which runs locally with the following credentials:

* Username: `root`
* Password: `nodespull-db-password`
* Database: `nodespull-db-database`
* Port: `3333`

You can change these configurations if you have an existing **MySQL** database that you'd like to connect to your nodespull app. 

*Please note that the current nodespull version only supports MySQL.*

Before we begin, make sure you:
* have the following code in your `<rootFile>.js` file:
    ```
    const $ = require("nodespull");

    $.server.ready();
    ```
* initialized your nodespull app using `node <rootFile>.js init`

## Connect to an existing database
You can provide your existing database's configurations in the `<rootFile>.js`:
```
const $ = require("nodespull");

const dbSettings = {
    username: "<username>",
    password: "<password>",
    host: "<host>",
    database: "<databaseName>",
    port: "<portNumber>" 
}

$.config.database(dbSettings);
$.server.ready();
```
Because you are connecting to your own database, there's no need to boot up nodespull db servers with `node <rootFile>.js boot`. 

In this case, you can simply run the following command in your terminal to start your app:
``` 
node <rootFile>.js run
```
Voila! You're all set! 

## Other Resources
* [Setting up your data model](https://github.com/kab-zac/nodespull/blob/master/Pending)
* [Table relations](https://github.com/kab-zac/nodespull/blob/master/Pending)



