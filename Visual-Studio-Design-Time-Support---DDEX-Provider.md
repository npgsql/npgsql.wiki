(by @kenjiuno)
Reference: https://github.com/npgsql/Npgsql/pull/213#issuecomment-42109168

# NpgsqlDdexProvider build tips

## VS2010 users

You'll need VS2010 Professional or greater.

SP0 users:
- Install: **Visual Studio 2010 SDK**
   http://www.microsoft.com/en-us/download/details.aspx?id=2680

SP1 users:
- Install: **Microsoft Visual Studio 2010 Service Pack 1 (Installer)**
   http://www.microsoft.com/en-us/download/details.aspx?id=23691
- Install: **Visual Studio 2010 SP1 SDK**
   http://www.microsoft.com/en-us/download/details.aspx?id=21835

If you need newer NpgsqlDdexProvider2010.pkgdef, create your own manually.
pkgdef is a kind of registry file for our DDEX registration.
*Note: It is needed only if you change contents of NpgsqlDataProviderRegistration class.*

Command example:

	H:\Dev\Npgsql\NpgsqlDdexProvider>"H:\Program Files (x86)\Microsoft Visual Studio 2010 SDK SP1\VisualStudioIntegration\Tools\Bin\CreatePkgDef.exe" /out=NpgsqlDdexProvider2010.pkgdef /codebase bin\Release-net40\NpgsqlDdexProvider.dll

Output:

	Visual Studio (R) PkgDef Creation Utility.
	Copyright (c) Microsoft Corporation. All rights reserved.
	
	CreatePkgDef : warning : The Assembly specified at 'bin\Release-net40\NpgsqlDdexProvider.dll' cannot be loaded because an alternate copy with the same identity
	exists in the Assembly probing path at 'H:\Dev\Npgsql\NpgsqlDdexProvider\bin\Release-net40\NpgsqlDdexProvider.dll'. The Assembly at 'H:\Dev\Npgsql\NpgsqlDdexPro
	vider\bin\Release-net40\NpgsqlDdexProvider.dll' will be loaded instead.
	Assembly: NpgsqlDdexProvider 1.0.0.0
	Output file: NpgsqlDdexProvider2010.pkgdef
	
	インストールされている製品:   NpgsqlDdexProviderPackage、Version 1.0
	パッケージ:          NpgsqlDdexProviderPackage {958b9481-2712-4670-9a62-8fe65e5beea7}
	サービス:          PostgreSQL Provider Object Factory
	
	SUCCEEDED:        NpgsqlDdexProvider

Check: **How to create a pkgdef file for your Visual Studio Package**    http://blogs.msdn.com/b/dsvst/archive/2010/03/08/how-to-create-a-pkgdef-file-for-your-visual-studio-package.aspx

## VS2012 users

You'll need VS2012 Professional or greater.

- Install: **Microsoft Visual Studio 2012 SDK**
  http://www.microsoft.com/en-us/download/details.aspx?id=30668
- Install: **Visual Studio 2012 Update 4**
  http://www.microsoft.com/en-us/download/details.aspx?id=39305

## VS2013 users

You'll need VS2013 Professional or greater.

- Install: **Microsoft Visual Studio 2013 SDK**
   http://www.microsoft.com/en-us/download/details.aspx?id=40758
- Install: **Visual Studio 2013 Update 2 RC** or later
   http://www.microsoft.com/en-us/download/details.aspx?id=42307



## How to check if Npgsql DDEX was correctly loaded.
(by @kenjiuno)
Reference: https://github.com/npgsql/Npgsql/pull/67#issuecomment-40281835

Here are tips to check.

- Check your connection dialog:
![addconn](https://cloud.githubusercontent.com/assets/5955540/2687365/0129b2fe-c24f-11e3-8d9e-6e193ca77d92.png)

- Make sure to edit both x86 and x64's machine.config.
VS2013 runs 64bit mode on x64 machine.
C:\Windows\Microsoft.NET\Framework\v4.0.30319\Config\machine.config
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Config\machine.config
```xml
  <system.data>
    <DbProviderFactories>
      <add name="Npgsql Data Provider" 
           invariant="Npgsql" 
           description=".Net Data Provider for PostgreSQL" 
           type="Npgsql.NpgsqlFactory, Npgsql, Version=2.0.12.91, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" 
           support="FF" />
    </DbProviderFactories>
  </system.data>
```

Note that the `Version` attribute above should match the version of the Npgsql Assembly you are using.


## How to debug Npgsql DDEX extension

In order to debug it, you will need to use the Experimental Instance of Visual Studio.

* In the NpgsqlDdex project, right click and select properties.
* Go to Debug tab
* Click on the radio button for Start External Program. Point it to the devenv.exe binary. On my machine it's located at

`C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\devenv.exe`

Then set the command line arguments to `/rootsuffix Exp`

Save everything and now, just right click the NpgsqlDdex project -> Debug -> Run in a new instance. A new Visual Studio instance should be run where the extension will be made available and you can debug it in the first visual studio instance.

Reference: http://stackoverflow.com/questions/9281662/how-to-debug-visual-studio-extensions
