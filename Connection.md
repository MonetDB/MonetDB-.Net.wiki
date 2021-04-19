# Connection

## Creating a connection
```
MonetDbConnection conn = new MonetDbConnection("Host=localhost;port=50000;Database=demo;username=monetdb;password=monetdb")
```

## Supported parameters
Supported parameters that for the connection string. Parameters are seperated by a `;`

* Host

Where the database is hosted. Tip: if you want a remote connection (for let's say a Raspberry Pi), when invoking `mserver5` use `mserver5 --set mapi_listenaddr=all`. This way, the database server is callable at the host name.

* username

  Username which is used to connect to the database.

* password

  Password which is used to connect to the database.

* database

Database name.

* poolminimum

  Minimum amount of sockets to be opened in the pool.

* poolmaximum

Maximum amount of sockets to be opened in the pool.
  If exceeded, a InvalidOperationException will be thrown.
