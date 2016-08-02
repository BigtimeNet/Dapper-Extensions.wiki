Using the built in ClassMapper, you can customize the mapping for a specific entity. The following is an example

```C#
public class MyModelMapper : ClassMapper<MyModel>
{
    public MyModelMapper()
    {
        //use a custom schema
        Schema("not_dbo_schema"); 

        //have a custom primary key
        Map(x => x.ThePrimaryKey).Key(KeyType.Assigned);

        //Use a different name property from database column
        Map(x=> x.Foo).Column("Bar");

        //Ignore this property entirely
        Map(x=> x.SecretDataMan).Ignore();

        //optional, map all other columns
        AutoMap();
    }
}
```

Note that the ClassMap has support for a wide variety of adjustments, and all of the column maps are coded to be fluent (so you can chain your mappings).

```C#
//example of a chained column mapping
Map(x => x.ThePrimaryKey).Key(KeyType.Assigned).Column("FieldNameIsDifferent");
```

##Using both a Query and a Table

In some circumstances, you may need to use a query to "pull" data from the system for a given object, and then a table to "write" data.  In that situation, you can use the TableNameForSelect property to specify the view you'd like to use.

Consider the following object model, where a companyName is returned read-only for each person in the db.  We'd like to populate CompanyName as a convenience property for Person, but we don't want DapperExtensions to attempt to save CompanyName back to the Person table.

```SQL
CREATE TABLE Person(
   Id int IDENTITY(1,1), 
   FirstNm varchar(25), 
   LastNm varchar(25), 
   CompanyId int NULL
)

CREATE TABLE Company(
   Id int IDENTITY(1,1), 
   CompanyNm varchar(250) NULL
)

CREATE VIEW PersonView AS 
   SELECT Person.*, Company.CompanyNm 
      FROM Person 
         LEFT OUTER JOIN Company ON Person.CompanyId=Company.Id

```

### Using TableNameForSelect to map to both Table and Query

Given the (simple) database structure above, we could probably just mark CompanyNm readOnly and move on (there is only one outer join on the query -- so SQL Server can figure out how to make updates to the query directly).

However, if you must use a read-only query to populate your object(s), then you can tell DapperExtensions to "read" from the view and "write" to the table just by adding TableNameForSelect to your Person object mapping:

```C#

public class Person {
   public int Id {get; private set;} 
   public string FirstNm  {get;set;} 
   public string LastNm {get;set;} 
   public int CompanyId {get;set;} 
   public string CompanyNm {get; private set;}
}

public class PersonMapper : ClassMapper<Person> {
   public PersonMapper() {
      Table("Person", "PersonView");
      Map(m => m.CompanyNm).ReadOnly();
      AutoMap();
   }
}

```

Note that we did two things here.  First, we specified PersonView as the "select" table name (so that DapperExtensions will build any SELECT statement using the query).  Then, we marked CompanyNm as Readonly (so that DapperExtensions wont try to update/insert that value into the Person table).