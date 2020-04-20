# Getting Started


## 1) Initialize your nodespull app
```
node <rootFile> init
```
After running the command, you should expect to see `nodespull-README.md` and `/nodespull` folder in your project.

## 2) Boot up the database servers
```
node <rootFile> boot
```
You can run `node <rootFile> status` to verify that `db-portal` and `db-server` are up and running on specific ports. 

## 3) Start your app server
Nodespull also integrates [nodemon](https://www.npmjs.com/package/nodemon) to detect file changes and automatically restart your app server when needed.
```
nodemon <rootFile> run
```
Your server should now be up and running! You should be able to access the app server and the db portal with the default information below or specified in the `nodespull-README.md` file. 
* app server: *http://localhost:8888*
* db portal : *http://localhost:8889*