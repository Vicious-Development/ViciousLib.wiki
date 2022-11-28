### Connection
By instantiating a Database object you'll have established a connection to a MySQL server.
### Purpose
Although the connection process is standard, the purpose for using a VLib implementation is very valuable. A lot of processes are automated by the Database object provided you use SQLCommands. Here's what is provided.

* If a table does not exist and is attempted to be searched through, it will be created.
* If a non-existent column is attempted to be accessed, the column will be added to the table.