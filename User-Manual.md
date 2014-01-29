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
