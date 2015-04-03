<html>
<head>
</head>
<body>
  <p>This document aims to make the Quantiweb database system as easy to  understand as posible.</p>
  <br><small>All values with a * are required</small>

####Index
[db_select](https://github.com/jjeroennl/quantiweb/wiki/Database#db_select)   
[db_custom](https://github.com/jjeroennl/quantiweb/wiki/Database#db_custom)   
[db_grab](https://github.com/jjeroennl/quantiweb/wiki/Database#db_grab)   
[db_numrows](https://github.com/jjeroennl/quantiweb/wiki/Database#db_numrow)   
[db_insert](https://github.com/jjeroennl/quantiweb/wiki/Database#db_insert)   
[db_update](https://github.com/jjeroennl/quantiweb/wiki/Database#db_update)   
[db_delete](https://github.com/jjeroennl/quantiweb/wiki/Database#db_delete)   
[db_create](https://github.com/jjeroennl/quantiweb/wiki/Database#db_create)   
[db_escape](https://github.com/jjeroennl/quantiweb/wiki/Database#db_escape)   
[db_array_escape](https://github.com/jjeroennl/quantiweb/wiki/Database#db_array_escape)   
[db_entry_exist](https://github.com/jjeroennl/quantiweb/wiki/Database#db_entry_exist)   

  <hr>
  <h3>db_select</h3>
  <code>db_select($what, $from, $where, $limit, $order, $custom);</code>

  <ul>
    <li>$what*: String, Name of column you want to get. Use * for all.</li>
    <li>$from*: String, From which table you want to get the data.</li>
    <li>$where: Array <br><code>$where = array("collumn_name" => "my value");</code></li>
    <li>$limit: Integer, maximum results</li>
    <li>$order: Array <br><code>$order = array("collumn_name" => "DESC/ASC")</code></li>
    <li>$custom: String, any additional SQL statement</li>
  </ul>
  Example:<br>
  <i>In this example we want to get all active plugins.</i>
  <br><br>
   ``` php
<?php
     $what = "value";
     $from = "system_settings";
     $where = array(
         "setting" => "plugins"
     )
     $limit = 1;
     $query = db_select($what, $from, $where, $limit);
     while($row = db_grab($query)){
        echo $row['value'];
     }
?>
   ```
  <hr>
  <h3>db_custom</h3>
  <code>db_custom($query);</code>
  <ul>
    <li>$query: String, the sql query you want to run.</li>
  </ul>
  Example:<br>
  
``` php
<?php
  $query = "SELECT * FROM system_settings";
  $result = db_custom($query);
  while($row = db_grab($query)){
    echo $row['value'];
  }
?>
```

<b>Warning: You can NOT delete tables or databases with db_custom(). Use [db_delete()](https://github.com/jjeroennl/quantiweb/wiki/Database#db_delete).</b>

  <hr>
  <h3>db_grab</h3>
  <code>db_grab($query);</code>
  <br>See db_select for usage.
  <hr>
  <h3>db_numrows</h3>
  <code>db_numrows($query);</code><br>
  see db_select for $query usage.<br>
  Example:<br>

``` php
<?php
  $query = db_select("*", "system_settings");
  echo db_numrows($query);
  //This will echo the number of results of the query.
?>
```

  <hr>
  <h3>db_insert</h3>
  <code>db_insert($table, $values);</code>
  <ul>
    <li>$table*: String, The table you want to insert the data.</li>
    <li>$values*: Array, The data you want to insert.</li>
  </ul>
  Example:<br>
``` php
<?php
  $table = "mytable";
  $array = array(
    "collumn_name" => "value"
  );
  db_insert($table, $array);
?>
```

  <hr>
  <h3>db_update</h3>
  <code>db_update($table, $set, $where);</code>
  <ul>
    <li>$table*: String, The table you want to insert the data.</li>
    <li>$values*: Array, The data you want to insert.</li>
    <li>$where: Array <br><code>$where = array("collumn_name" => "my value");</code></li>
  </ul>
  Example:<br>
``` php
<?php
  $table = "mytable";
  $set = array(
    "collumn_name" => "value"
  );
  $where =  array(
    "another_collumn_name" => "another_value"
  );
  db_update($table, $set, $where);
?>
```

  <hr>
  <h3>db_delete</h3>
  <code>db_delete($from, $where, $verification)</code><br>
  <b><font color="red">db_delete will give your plugin a low ranking!</font></b><br>
  <ul>
    <li>$table*: String, The table you want to insert the data.</li>
    <li>$where*: Array <br><code>$where = array("collumn_name" => "my value");</code></li>
    <li>$verification*: Integer, 1 or 0. If int is 0 the query will NOT work. You can use this to make a user-dialog for example.</li>
  </ul>
  Example:<br>
``` php
<?php
  $table = "mytable";
  $where =  array(
    another_collumn_name" => "another_value"
  );
  $verification = 1;
  db_delete($table, $where, $verification);
?>
```

  <hr>
  <h3>db_create</h3>
  <code>db_create($table, $attributes, $primary_key);</code>
  <ul>
    <li>$table*: String, The table you want to insert the data.</li>
    <li>$attributes: Array <br><code>$attributes = array("collumn_name" => "type, e.g. TEXT or INT and extra info e.g. DEFAULT null");</code></li>
    <li>$primary_key: String, collumn_name of primary key.
  </ul>
  Example:<br>
``` php
<?php
  $table = "my_new_table";<br>
  $attributes = array(
    "title" => "TEXT",
    "content" => "TEXT"
    "content_id" => "INT NOT NULL AUTO_INCREMENT"
  );
  $primary_key = "content_id";
  db_create($table, $attributes, $primary_key);
?>
```

  <hr>
  <h3>db_escape</h3>
  <code>db_escape($string);</code>
  <ul>
    <li>$string*: String, The string you want to escape</li>
  </ul>
  Example:<br>
``` php
<?php
  $string = "Hello world!";
  $newstring = db_escape($string);
  //This will return "Hello world\!"
?>
```

  <hr>
  <h3>db_array_escape</h3>
  <code>db_array_escape($array, $key);</code>
  <ul>
    <li>$array*: Array, The array you want to escape</li>
    <li>$key: Integer, set to 1 if you want to escape a 3d array</li>
  </ul>
  Example without key:<br>
``` php
<?php
  $array = array("Hello world!", "H@llo W()rld");
  $newarray = db_array_escape($array);
  //This will return array("Hello world\!", "H\@llo W\(\)rld");
?>
```

  Example with key:<br>

  ``` php
  <?php
    $array = array(
      "world1!" => "Hello world!",
      "world2!" => "H@llo W()rld"
    );
    $newarray = db_array_escape($array);
    /*This will return
        $array = array(
          "world1\!" => "Hello world\!",
          "world2\!" => "H@llo W\(\)rld"
        );
    */
  ?>
  ```

  <hr>
  <h3>db_entry_exist</h3>
  <code>db_entry_exist($table, $where);</code>
  <br>This will return the <code>db_numrows()</code> value without the need of a separate query.
  <hr>
  <h3>db_table_exist</h3>
  <code>db_table_exist($table)</code>
  <ul>
    <li>$table: String, name of a table</li>
  </ul>
  Example:<br>
  <small>In this example we want to create a table, if it doens't already exists.</small><br>
``` php
<?php
  if(!db_table_exist($table)){
    db_create($table, ...);
  }
?>
```

</body>
</html>
