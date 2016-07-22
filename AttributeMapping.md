The original version of DapperExtensions does not include any attribute-based mapping.  If your POCO doesn't match (more or less) your SQL table, then you should use a [ClassMapper](https://github.com/BigtimeNet/Dapper-Extensions/wiki/AutoClassMapper) to re-align your objects and your data access layer.

Many people, however, prefer the simplicity of adding attributes to their POCO objects in order to achieve that same alignment.  So, in the DNX version of DapperExtenions, we've added a simple AttributeBasedMapper class.

## Using the AttributeBasedMapper

To use this as your default ClassMapper, you can just set it in the DapperExtensions configuration:

```C#
DapperExtensions.DapperExtensions.DefaultMapper = typeof(AttributeBasedMapper<>);
```

### Decorating Objects for the AttributeBasedMapper

For POCO objects that use the AttributeBasedMapper, the system will assume that tableName, Key and ReadOnly attributes are all dictated by attributes on the base POCO object.  Note that you can still override your default ClassMap with a custom one (eg - if you've declared a class mapper for a specific object, then that mapper takes precedence over any attributes you've defined on the class).

It's also important to note that there's no mixy-matchy going on here.  You can use a custom class mapper OR an attribute mapper, but you can't use both attributes AND a custom mapper.  Attempting to code that sent one of our programmers backwards in time (he's never been heard from again).

**Example Attributes**

Below is an example of the Person class, decorated with attributes in order to show how they are used.

```c#
[Table("Persons")]
public class Person
{
    [Key(KeyType.Identity)]
    public int PersonKey { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public bool Active { get; set; }
    [ReadOnly()]
    public DateTime DateCreated { get; set; }
}
```

The following attributes can be applied to properties in your model:

**[Table("TableName")]** - This is the same as the TableName property in a custom class mapper.  Specify a DB table name, and that's what we'll use for all the SQL statements we generate.

**[Column("Nm")]** - same as the column mapper's "column" property:  sets the DB name of the column to which this property is bound.

**[Key(KeyType)]** - Indicates one or more fields which makeup the table's primary key.  The system will assume your Key is of KeyType.Identity unless you specify a different KeyType in the attribute constructor.

**[ReadOnly(true)]** - Properties decorated with ReadOnly(true) are only used for selects and are excluded from inserts and updates. This would be useful for fields like CreatedDate where the database generates the date on insert and you never want to modify it.

