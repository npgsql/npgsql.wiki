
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


## Samples ##

## ef_db_first_sample instruction

This sample shows how to use Npgsql with Entity Framework Database First development. ( Npgsql still doesn't have Visual Studio design time support for working with Entity Framework, but this is being worked on this pull request: https://github.com/npgsql/Npgsql/pull/67 )

This sample was contributed by Kenji Uno: https://github.com/npgsql/Npgsql/pull/100#issuecomment-30314547

This sample uses Kenji's tool called EdmGen06. It is similar to MS.net edmgen with some improvements. 


Tested on:
- Windows 8.1 Pro with Media Center x64
- PostgreSQL 9.3.1, compiled by Visual C++ build 1600, 64-bit

### Create a database
With command line:
```
createdb ef_db_first_sample 
```

If you can invoke SQL commands, try:
```
CREATE DATABASE ef_db_first_sample
  WITH ENCODING='UTF8'
       TEMPLATE=template0
       LC_COLLATE='C'
       LC_CTYPE='C'
       CONNECTION LIMIT=-1;
```

### Add role "npgsql_tests" with pass "npgsql_tests"
Invoke SQL commands:
```
CREATE ROLE npgsql_tests LOGIN
  PASSWORD 'npgsql_tests'
  NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
```

### Create sample tables: Blog and Post
Invoke SQL commands:
```
CREATE TABLE "Blog"
(
  "BlogId" serial NOT NULL,
  "Name" character varying(255),
  CONSTRAINT "Blog_pkey" PRIMARY KEY ("BlogId")
);

CREATE TABLE "Post"
(
  "PostId" serial NOT NULL,
  "Title" character varying(255),
  "Content" character varying(8000),
  "BlogId" integer,
  CONSTRAINT "Post_pkey" PRIMARY KEY ("PostId"),
  CONSTRAINT "Post_BlogId_fkey" FOREIGN KEY ("BlogId")
      REFERENCES "Blog" ("BlogId") MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
);
```

Grant permissions to role npgsql_tests:
```
GRANT SELECT, UPDATE, INSERT, DELETE ON TABLE "Blog" TO npgsql_tests;
GRANT SELECT, UPDATE, INSERT, DELETE ON TABLE "Post" TO npgsql_tests;

GRANT SELECT, UPDATE ON TABLE "Blog_BlogId_seq" TO npgsql_tests;
GRANT SELECT, UPDATE ON TABLE "Post_PostId_seq" TO npgsql_tests;
```

### Generate an edmx file from your database
EdmGen06 is a partially compatible tool to Microsoft's EdmGen.

The latest binary releases will be available at https://github.com/kenjiuno/EdmGen06/wiki

Extract the files somewhere.

Launch command prompt.

Enter EFv4 directory.

Try next command.
```
EdmGen06 ^
  /ModelGen ^
  "Port=5432;Encoding=UTF-8;Server=127.0.0.1;Database=ef_db_first_sample;UserId=npgsql_tests;Password=npgsql_tests;Preload Reader=true;" ^
  "Npgsql" ^
  "Blogging" ^
  "public" ^
  "3.0"
```

You will see output like following lines:
```
EdmGen06 Information: 101 : ModelGen v3
EdmGen06 Information: 101 : Getting System.Data.Common.DbProviderFactory from 'Npgsql'
EdmGen06 Information: 101 : Npgsql.NpgsqlFactory, Npgsql, Version=2.1.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7
EdmGen06 Information: 101 : file:///H:/Dev/EdmGen06/test/EFv4/Npgsql.DLL
EdmGen06 Information: 101 : Ok
EdmGen06 Information: 101 : Connecting
EdmGen06 Information: 101 : Connected
EdmGen06 Information: 101 : Getting System.Data.Common.DbProviderServices from 'Npgsql'
EdmGen06 Information: 101 :  from IServiceProvider.GetService method
EdmGen06 Information: 101 : Npgsql.NpgsqlServices, Npgsql.EntityFrameworkLegacy, Version=2.1.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7
EdmGen06 Information: 101 : file:///H:/Dev/EdmGen06/test/EFv4/Npgsql.EntityFrameworkLegacy.DLL
EdmGen06 Information: 101 : Ok
EdmGen06 Information: 101 : Get ProviderManifestToken
EdmGen06 Information: 101 : Get ProviderManifest
EdmGen06 Information: 101 : Get StoreSchemaDefinition
EdmGen06 Information: 101 : Get StoreSchemaMapping
EdmGen06 Information: 101 : Write temporary ProviderManifest ssdl
EdmGen06 Information: 101 : Write temporary ProviderManifest msl
EdmGen06 Information: 101 : Checking ProviderManifest version.
EdmGen06 Information: 101 : ProviderManifest v1
EdmGen06 Information: 101 : Write temporary ProviderManifest csdl
EdmGen06 Information: 101 : Getting SchemaInformation
EdmGen06 Information: 101 : Ok
EdmGen06 Information: 101 : Table: public.Blog
EdmGen06 Information: 101 :  TableColumn: BlogId
EdmGen06 Information: 101 :  TableColumn: Name
EdmGen06 Information: 101 : Table: public.Post
EdmGen06 Information: 101 :  TableColumn: PostId
EdmGen06 Information: 101 :  TableColumn: Title
EdmGen06 Information: 101 :  TableColumn: Content
EdmGen06 Information: 101 :  TableColumn: BlogId
EdmGen06 Information: 101 : Constraint: Post_BlogId_fkey
```

### Blogging.App.config
Open "Blogging.App.config" generated by EdmGen06.
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <!--configSections has to be FIRST element!-->
  <configSections>
    <!--for EF6.0.x -->
    <!--you don't need this. your nuget will setup automatically-->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <system.data>
    <DbProviderFactories>
      <!--for EF4.x and EF6.0.x -->
      <!--you may need this. if you don't modify machine.config-->
      <remove invariant="Npgsql" />
      <add name="Npgsql - .Net Data Provider for PostgreSQL" invariant="Npgsql" description=".Net Data Provider for PostgreSQL" type="Npgsql.NpgsqlFactory, Npgsql, Version=2.1.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" />
    </DbProviderFactories>
  </system.data>
  <connectionStrings>
    <!--for EF4.x and EF6.0.x -->
    <add name="BloggingEntities" connectionString="metadata=Blogging.csdl|Blogging.ssdl|Blogging.msl;provider=Npgsql;provider connection string=&quot;Port=5432;Encoding=UTF-8;Server=127.0.0.1;Database=ef_db_first_sample;UserId=npgsql_tests;Password=npgsql_tests;Preload Reader=true;&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>
  <entityFramework>
    <providers>
      <!--for EF6.0.x -->
      <!--you need this. add it manually-->
      <provider invariantName="Npgsql" type="Npgsql.NpgsqlServices, Npgsql.EntityFrameworkLegacy, Version=2.1.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" />
    </providers>
  </entityFramework>
</configuration>
```

Take the element and its children: &lt;system.data&gt;
Take the element and its children: &lt;connectionStrings&gt;

### Create an application with VisualStudio2012ExpressForDesktop
Template: Console Application (C#)
Name: DBFirstNewDatabaseSample

### Edit your App.config
1. Add the elements: &lt;system.data&gt;
1. Add the elements: &lt;connectionStrings&gt;

Your App.config will look like:
```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
  </startup>
  <system.data>
    <DbProviderFactories>
      <!--for EF4.x and EF6.0.x -->
      <!--you may need this. if you don't modify machine.config-->
      <remove invariant="Npgsql" />
      <add name="Npgsql - .Net Data Provider for PostgreSQL" invariant="Npgsql" description=".Net Data Provider for PostgreSQL" type="Npgsql.NpgsqlFactory, Npgsql, Version=2.1.0.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" />
    </DbProviderFactories>
  </system.data>
  <connectionStrings>
    <!--for EF4.x and EF6.0.x -->
    <add name="BloggingEntities" connectionString="metadata=Blogging.csdl|Blogging.ssdl|Blogging.msl;provider=Npgsql;provider connection string=&quot;Port=5432;Encoding=UTF-8;Server=127.0.0.1;Database=ef_db_first_sample;UserId=npgsql_tests;Password=npgsql_tests;Preload Reader=true;&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>
</configuration>
```

### Add Blogging.edmx

Add "Blogging.edmx" generated by EdmGen06, to your project.

### Edit the property of Blogging.edmx

Custom tool: EntityModelCodeGenerator
Build action: EntityDeploy

### Copy Npgsql.dll and Npgsql.EntityFrameworkLegacy.dll

Copy "Npgsql.dll" and "Npgsql.EntityFrameworkLegacy.dll" files into your project folder.

Edit the property:
- Set "Copy to Output Directory" to "Copy if newer".

### Reading & Writing Data
Edit your Program.cs
```
using System;
using System.Linq;

namespace DBFirstNewDatabaseSample {
    class Program {
        static void Main(string[] args) {
            using (var db = new BloggingEntities()) {
                // Create and save a new Blog
                Console.Write("Enter a name for a new Blog: ");
                var name = Console.ReadLine();

                var blog = new Blog { Name = name };
                db.Blog.AddObject(blog);
                db.SaveChanges();

                // Display all Blogs from the database
                var query = from b in db.Blog
                            orderby b.Name
                            select b;

                Console.WriteLine("All blogs in the database:");
                foreach (var item in query) {
                    Console.WriteLine(item.Name);
                }

                Console.WriteLine("Press any key to exit...");
                Console.ReadKey();
            }
        }
    }
}
```

Launch, and enjoy it!

```
Enter a name for a new Blog: my first blog
All blogs in the database:
my first blog
Press any key to exit...
```