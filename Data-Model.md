There are two ways to create a table using nodespull CLI:
* With an auto-generated primary key, named `id`:
    ```
    create table <tableName>
    ```

* With a custom primary key, where `type` can either be `int` or `string`:
    ```
    create table <tableName> <attribute>:<type>
    ```

After running either of the commands, you should see the `/app.modules/tables/<tableName>` folder with the following files: 
* `<tableName>.model.js` to specify table attributes
* `<tableName>.relation.js` to define table relations 

In this tutorial, we will focus on `<tableName>.model.js` to define your table attributes.

## Define table attributes
You can define your table attributes using `<key>:<value>` pairs:
* `key` is the attribute name
* `value` is the attribute type

In the `<tableName>.model.js` file, you should have the following:
```
const {Database} = require("nodespull")
const {type} = require("nodespull/core/type/db")

Database.defineTable( "user" ).as({
   <attributeName>:type.<attributeType>
})
```
* `attributeName` is an alphanumeric string, case sensitive, and must start with a letter
* `attributeType` can be any of the following:
    * `string`
    * `int`
    * `text('tiny')`
    * `text('long')`
    * `float`
    * `time`
    * `date`
    * `dateOnly`
    * `char`
    * `bigInt`
    * `blob`
    * `boolean`

Nodespull will create SQL tables based on your model definitions.

## Other Resources
* [Custom configurations for you database](https://github.com/kab-zac/nodespull/wiki/Database-Configurations)
* [Table relations](https://github.com/kab-zac/nodespull/blob/master/Pending)
