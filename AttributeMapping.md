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

