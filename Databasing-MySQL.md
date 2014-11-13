TacoAPI includes a database system for easy MySQL Querying. 

## Learning SQL
If you have no idea what SQL is, it is recommended you learn, as it can be really helpful in a plugin or application. [http://www.w3schools.com/sql/](W3Schools) has some tutorials, as well as a nice *try it yourself* feature.

## Connecting to a Database
If you are using the TacoAPI Bukkit plugin, you don't need to worry about this step. The necessary variables are found within the plugin's config. The `Database` object can be accessed via:

```java
TacoAPI.getDB();
```

If you are not using the Bukkit plugin, you can still use the classes found in the `com.kill3rtaco.api.database` package by creating a new instance of `Database` and storing somewhere within your program:

```java
Database db = new Database(host, port, dbName, username, password);
```

## Writing to the Database/Running Queries
For queries using `UPDATE` and the like, running a query is as simple as:

```java
//db is an instance of Database
db.write(sql);
```

Where `sql` is a `String` with the query you want to run.

## Reading from the Database
Reading is similiar to writing, but a `QueryResults` object is returned:

```java
//db is an instance of Database
QueryResults query = db.read(sql, params);
```

Where `sql` is the query and `params` are the parameters. `params` is optional, but is required for advanced queries such as:

```sql
SELECT `name` FROM `players` WHERE `name`=?
```

In this case, you would use `read()` as:

```java
String sql = "SELECT `name` FROM `players` WHERE `name`=?";
QueryResults query = db.read(sql, "trevor");
```

This is the same as running 

```sql
SELECT `name` FROM `players` WHERE `name`='trevor'
```

But is safer to use, due to [http://en.wikipedia.org/wiki/SQL_injection](SQL Injection).

### Getting Data from the QueryResults Object
There are two ways to get (or rather, loop through) data from a query results object: a normal `for` loop, and an advanced `for` loop.

#### Normal for Loop
The database system in TacoAPI was (originally) designed to resemble that of DeityAPI. The system became more object-oriented later, but this method still works.

Suppose we have the following data in our MySQL database, in a table called `players`:

| name          | times_kicked | times_muted | banned |
|:--------------|-------------:|------------:|:------:|
| TrevorTheTRex |       0      |     343     | false  |
| KILL3RTACO    |       0      |       0     | false  |
| ImNotTakeo    |       7      |      77     |  true  |

And we run our query in Java:

```java
String sql = "SELECT * FROM `players`"
QueryResults query = db.read(sql);
```

The results returned would be the same data seen in the above table (because we didn't add a `WHERE` clause). We can loop through this data via a `for` loop:

```java
for(int i=0; i<query.rowCount(); i++){
    String name = query.getString(i, "name");
    int timesKicked = query.getInteger(i, "times_kicked");
    int timesMuted = query.getInteger(i, "times_muted");
    boolean isBanned = query.getInteger(i, "banned");
}
```

All `get*()` methods in the `QueryResults` class take an `int` and a `String`. The first parameter is the index of the row, starting at 0. The second parameter is the name of the column.

#### Advanced for Loop
Regard the table above. We're using the same table in this example. The code to run the query is same as above to. However, we are using an advanced for loop this time, using the `QueryResultsRow` class:

```java
for(QueryResultsRow row : query){
    String name = row.getString("name");
    int timesKicked = row.getInteger("times_kicked");
    int timesMuted = row.getInteger("times_muted");
    boolean isBanned = row.getInteger("banned");
}
```
The methods are similar to those in the `QueryResults` class, but you do not need to supply an index parameter.