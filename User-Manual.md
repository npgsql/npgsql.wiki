## 1. What is Npgsql?

Npgsql is a .Net Data Provider for the PostgreSQL Database Server.

It allows a .Net client application (Console, WinForms, ASP.NET, Web Services...) to send and receive data with a PostgreSQL server. It is actively developed based on the guidelines specified in the .Net documentation.


## 2. How to get and compile Npgsql

## 3. Npgsql Usage

This section explains Npgsql usage in a .Net application (Windows or ASP.NET). If you have experience developing data access applications using the Sql Server, OleDB or ODBC.NET providers, you will find that Npgsql is very similar, in most respects equally or more robust, and backed by an active community.

In order to use Npgsql, the PostgreSQL server must be listening to TCP/IP connections. TCP connections are enabled by default on 8.0 + servers. Previous versions should have postmaster started with the "-i" option. Check PostgreSQL Documentation for details: http://www.postgresql.org/docs/7.4/static/postmaster-start.html

Note: Npgsql is still under development. Only features currently supported will be demonstrated. As Npgsql matures, more functionality will become available.

### Adding required namespaces to your source file

First, in order to access Npgsql objects more easily (i.e. Intellisense in Visual Studio .Net), you need to instruct the compiler to use the Npgsql namespace. As you manipulate data retrieved by Npgsql, classes in System.Data will also be required. In C#, add this directive to the appropriate page or class:

```c#
using System.Data;
using Npgsql;
```

If you are using ASP.NET without code-behind files, you may need to add the following lines in top of your ASPX pages:

```c#
<%@ Assembly name="System.Data" %>
<%@ Assembly name="Npgsql" %>
```

### Establishing a connection

To establish a connection to a server located at IP 127.0.0.1, port 5432, as user "joe", with password "secret", on database "joedata", open NpgsqlConnection with the following connection string:

```c#
using System;
using System.Data;
using Npgsql;

public class NpgsqlUserManual
{
  public static void Main(String[] args)
  {
    NpgsqlConnection conn = new NpgsqlConnection("Server=127.0.0.1;Port=5432;User Id=joe;Password=secret;Database=joedata;");
    conn.Open();
    conn.Close();
  }
}
```

### Connection String parameters
When establishing a connection, NpgsqlConnection accepts many parameters which modify its behavior. Here is the list of current parameters you can tweak: 

- Server 
  * Address/Name of PostgreSQL Server    
- Port
  * Port to connect to
- Protocol 
  * Protocol version to use, instead of automatic; Integer 2 or 3
- Database
  * Database name. Defaults to user name if not specified
- User Id
  * User name
- Integrated Security
  * Set to use windows integrated security. Default=false
- Password
  * Password for clear text authentication
- SSL
  * True or False. Controls whether to attempt a secure connection. Default = False
- ApplicationName
  * The Application Name that will show against this connection in pg_stat_activity
- Pooling
  * True or False. Controls whether connection pooling is used. Default = True
- MinPoolSize
  * Min size of connection pool. Min pool size, when specified, will make NpgsqlConnection pre-allocate the specified number of connections with the server. Default: 1
- MaxPoolSize
  * Max size of connection pool. Pooled connections will be disposed of when returned to the pool if the pool contains more than this number of connections. Default: 20
- Encoding
  * Obsolete. Always returns the string "Unicode", and silently ignores attempts to set it.
- Timeout
  * Time to wait for connection open in seconds. Default is 15.
- CommandTimeout
  * Time to wait for command to finish execution before throw an exception. In seconds. Default is 20.
- Sslmode
  * Mode for ssl connection control. Can be one of the following:
  * Prefer
    * If it is possible to connect via SLL, SSL will be used.
  * Require
    * If an SSL connection cannot be established, an exception is thrown.
  * Allow
    * Not supported yet; connects without SSL.
  * Disable
    * No SSL connection is attempted.
  * The default value is "Disable".
- ConnectionLifeTime
  * Time to wait before closing unused connections in the pool, in seconds. Default is 15.
- SyncNotification
  * Specifies if Npgsql should use synchronous notifications
- SearchPath
  * Changes search path to specified and public schemas.
- Preload Reader
  * If set to "true" (the default is "false") this causes datareaders to be loaded in their entirety before ExecuteReader returns.

  * This results in less performance (especially in the case of very large recordsets, in which case the level of performance could be intolerable), but is left as an option to cover a particular potential backwards-compatibility issue with previous versions of Npgsql.

  * According to the ADO.NET documentation, while an IDataReader is open the IDbConnection used to obtain it is "busy" and cannot be used for any other operations (with a few documented exceptions to this rule). Npgsql enforces this rule and hence while an NpgsqlDataReader is open most other operations on the NpgsqlConnection used to obtain it will result in an InvalidOperationException (Npgsql relaxes the rule in allowing you to use a connection if an NpgsqlDataReader has been read to the end of it's resultset(s) even if it hasn't been closed, since at this point it is no longer using any resources from the connection).

  * Previously however, Npgsql allowed users to completely ignore this rule. This was entirely a side-effect of internal implementation issues, and strictly speaking has never been supported (since it always violates the ADO.NET specification) but that will be little comfort should you suddenly find previously working code is broken. Hence if you find a problem with this change you can use this connection-string option to move back to the previous behaviour.

  * If you do use it however, you should do so as a stop-gap before fixing the code in question for two reasons:

    * Performance and, particularly, scalability is much better without this option.
    * Such code will be likely to fail, should you at any point want to extend to support a different data provider.
- Use Extended Types
  * This option affects whether DataAdaptors expect to use the .NET System.DateTime type or the Npgsql date and time types like NpgsqlTimeStamp which has functionality and ranges beyond that of System.DateTime. Either option allows both the Npgsql and System types to be used, but if set to "true" DataAdaptors will expect to be passed the specific Npgsql type for the field in question, whereas if set to "false" they will expect System.DateTime.

  * This option is experimental and will hopefully its impact will be reduced or removed in later releases.

  * The default is "false".

- Compatibility
  * This version is intended as a simpler method of dealing with breaking changes to adding yet more and more connection string options. It takes a single value in the form of a version number (a.b[.c[.d]]). Changes that could break existing code will, when possible, copy the behaviour prior of version number. The first such version is 2.0.2.1, so a value of "2.0.2" would not have its new behaviour.
Version	Behaviour
  * 2.0.2	
    * GetOrdinal will return -1 if the field name is not found.
GetOrdinal is kana-width sensitive.
  * 2.0.2.1	
    * GetOrdinal will throw IndexOutOfRangeException if the field name is not found.
GetOrdinal is kana-width insensitive.

### Using NpgsqlCommand to add a row in a table

### Getting a single result value using the NpgsqlCommand.ExecuteScalar() method

### Getting a full result set with NpgsqlCommand.ExecuteReader() method and NpgsqlDataReader

### Using parameters in a query

### Using prepared statements

### Function calling

### Getting full results in a DataSet object: Using refcursors

### Using output parameters in a query

### Working with .NET Datasets

### Working with strongly typed datasets

### Working with binary data and bytea datatype

### Working with large object support

### Retrieving last inserted id on a table with serial values

### Cancelling a command in progress

### Working with Notifications

### Fast bulk data copy into a table

### Fast bulk data copy from a table or select

### System.Transactions Support

### Working with search paths

### Working with Arrays

### Using Npgsql Logging support

### Npgsql design time support - VS.Net support

### ConnectionPool considerations

### Using Npgsql with ProviderFactory

### Supported data types
