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
