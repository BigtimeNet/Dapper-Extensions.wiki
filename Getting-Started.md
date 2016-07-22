The following guide will walk you through getting started with Dapper and DapperExtensions-dnx in a .Net Core project.

### Installation
Dapper Extensions is shipped as a single file. This is necessary in order to prevent locking down on a single version of Dapper, which is also shipped as a single file.

_Note: If you look at the source code, you will see that we actually have our code broken into multiple files.  Before each release, we use a script (CombineFiles.ps1) to combine all of the classes into a single file._

**Using Nuget (Recommended)**

The easiest way to use Dapper Extensions is through [Nuget](http://nuget.org/List/Packages/DapperExtensions-dnx).  Simply issue the following command at the Package Manager Console in Visual Studio:

```
PM> Install-Package DapperExtensions-dnx
```

**Manual Installation**

Alternatively, you can clone the repository and execute the CombineFiles.ps1 script.  This script will combine all of the appropriate files and then generate an output file.  Simply include the output file in your project. 

You will also need to include the latest version of [Dapper](https://github.com/SamSaffron/dapper-dot-net) in your project.

### Accessing your DTO Objects with the DapperExtension Namespace

Once the extensions are added to your project, you can reference any of them by simply adding a using DapperExtensions; statement to the top of your class file.  For examples of what the extensions can do, take a look at the [wiki home page](https://github.com/BigtimeNet/Dapper-Extensions/wiki).

**Basic Configuration**

The extensions use SQLServer dialect by default, but you can switch to support for another DB dialect by configuring the extensions in your program's startup.  

Note that this configuration needs to be done before you create/use your IDBConnection object(s), so most people add a DBConnectionFactory of some kind to their projects and execute this code inside of that object's startup.

That is the approach we are showing in the code below (where we declare a factory that uses a SQLLite dialect and then access all of our IDBConnection objects from that factory).  Note that the sample factory below is creating+opening the connection which may not be appropriate if you aren't keeping the code inside your using statement simple.

### 1.  Create a ConnectionFactory object.

```c#
public interface IDBContextFactory {
	IDbConnection GetConnection();
}

public class SQLLiteDbContext : IDBContextFactory {
	public SQLLiteDbContext() {
		DapperExtensions.DapperExtensions.SqlDialect = new DapperExtensions.Sql.SqliteDialect();
	}
	public IDbConnection GetConnection() {
		var cn = new SqliteConnection("Data Source=file::memory:?cache=shared");
		cn.Open();
		return cn;
	}
}
```

### 2.  Create your factory object

```c#

//eg - here's code to create your factory object inside of your ASP.Net startup.cs file
public void ConfigureServices(IServiceCollection services)
{
	...
	services.AddSingleton<IDBContextFactory>(new SQLLiteDbContext());
}

```

### 3.  Use your factory to generate IDBConnections 

```c#

// (code here assumes you've passed your factory as a variable called _myFactory)
using (IDBConnection cn = new _myFactory.GetConnection())
{
    cn.Open();
    int personId = 1;
    Person person = cn.Get<Person>(personId);	
    cn.Close();
}
```
