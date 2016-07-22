One of the goals in using DapperExtensions is to minimize the amount of hard-coded SQL within your application.  That makes your system much easier to unit test, and it makes transitioning between databases back-ends (a hypothetical that I have never, in 25 years, actually seen enacted but which ORM vendors around the globe seem to feel is an everyday occurrence) easy(ish).

**The Case Against using Predicates**
The disadvantage of adding a layer of abstraction above your raw SQL code is -- of course -- loss of control and a degradation of performance (reflection is kinda slow, and you may still be better at writing SQL code that we are).  It is, I'm sure, why the original authors of Dapper chose to keep this type of abstraction out of the base assembly.

**So.  Yeah.**
OK.  So.  You're using DapperExtensions (which means you've made peace with that basic tradeoff).  Your goal, now, can be to write as little raw SQL as possible in the service of testability and portability.  Note that DapperExtensions is not a full-fledged ORM -- attempting to eradicate SQL from every corner of your project. It's a micro-orm.  Its goals are more modest:  let's cleanup as much as we can, and then drop down to raw SQL when the mop/broom approach isn't getting the job done.

**Enter: The Predicate**
Let's take a look, then, at what will replace SQL where clauses in your DapperExtensions based project:  the predicate.

In the examples below we will use the following model:

```C#
public class Person
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public bool Active { get; set; }
    public DateTime DateCreated { get; set; }
    public DateTime AnniversaryDate { get; set; }
    public DateTime LastBonusDate { get; set; }
}
```
### Simple FieldPredicate Operation
To create a simple predicate, just create a FieldPredicate and pass it to your Get/Insert/Update/Count operation. FieldPredicate expects a generic type which allows for strong typing. 

In the example below, we are returning all Persons where the Active value is equal to true.

_Code_
```C#
using (SqlConnection cn = new SqlConnection(_connectionString))
{
    cn.Open();
    var predicate = Predicates.Field<Person>(f => f.Active, Operator.Eq, true);
    IEnumerable<Person> list = cn.GetList<Person>(predicate);
    cn.Close();
}
```

_Generated SQL_
```SQL
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated] 
FROM [Person]
WHERE ([Person].[Active] = @Active_0)
```

**IN Clause**
TODO: Demonstrate that you can pass an IEnumerable as the value to acheive WHERE x IN ('a','b') functionality

### Compound Predicate (Replacing AND/OR clauses)

Compound predicates are achieved through the use of predicate groups. For each predicate group, you must choose an operator (AND/OR).  Each predicate that is added to the group will be joined with the specified operator.

Multiple predicate groups can be joined together since each predicate group implements IPredicate.

In the example below, we create a predicate group with an _AND_ operator:

_Code_
```C#
using (SqlConnection cn = new SqlConnection(_connectionString))
{
    cn.Open();
    var pg = new PredicateGroup { Operator = GroupOperator.And, Predicates = new List<IPredicate>() };
    pg.Predicates.Add(Predicates.Field<Person>(f => f.Active, Operator.Eq, true));
    pg.Predicates.Add(Predicates.Field<Person>(f => f.LastName, Operator.Like, "Br%"));
    IEnumerable<Person> list = cn.GetList<Person>(pg);
    cn.Close();
}
```

_Generated SQL_
```SQL
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated] 
FROM [Person] 
WHERE (([Person].[Active] = @Active_0) 
      AND ([Person].[LastName] LIKE @LastName_1))
```

### Multiple Compound Predicates (Predicate Group)

Since each predicate groups implement IPredicate, you can chain them together to create complex compound predicates.

In the example below, we create two predicate groups and then join them together with a third predicate group:

_Code_
```C#
using (SqlConnection cn = new SqlConnection(_connectionString))
{
    cn.Open();
    var pgMain = new PredicateGroup { Operator = GroupOperator.Or, Predicates = new List<IPredicate>() };

    var pga = new PredicateGroup { Operator = GroupOperator.And, Predicates = new List<IPredicate>() };
    pga.Predicates.Add(Predicates.Field<Person>(f => f.Active, Operator.Eq, true));
    pga.Predicates.Add(Predicates.Field<Person>(f => f.LastName, Operator.Like, "Br%"));
    pgMain.Predicates.Add(pga);

    var pgb = new PredicateGroup { Operator = GroupOperator.And, Predicates = new List<IPredicate>() };
    pgb.Predicates.Add(Predicates.Field<Person>(f => f.Active, Operator.Eq, false));
    pgb.Predicates.Add(Predicates.Field<Person>(f => f.FirstName, Operator.Like, "Pa%", true /* NOT */ ));
    pgMain.Predicates.Add(pgb);

    IEnumerable<Person> list = cn.GetList<Person>(pgMain);
    cn.Close();
}
```

_Generated SQL_
```SQL
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated] 
FROM [Person] 
WHERE 
   ((([Person].[Active] = @Active_0) AND ([Person].[LastName] LIKE @LastName_1)) 
   OR (([Person].[Active] = @Active_2) AND ([Person].[FirstName] NOT LIKE @FirstName_3)))
```

### PropertyPredicate (Comparing Fields instead of variables)

So, now we have the tools we need to create where clauses based on value queries.  But, what if you want to pull all of the people who's last bonus is before their anniversary date?  In other words -- what if our where clause is a comparison of two field values, not a property value and a field?

This work is what the PropertyPredicate was designed to achieve.  Here, for example is code to pull people where AnniversaryDate > LastBonusDate:

_Code_
```C#
using (IDBConnection cn = new SqlConnection(_connectionString))
{
    var p = Predicates.Property<Person>(f => f.AnniversaryDate, Operator.Gt, f.LastBonusDate);
    IEnumerable<Person> list = cn.GetList<Person>(p);
}
```

_Generated SQL_
```SQL
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated]
 , [Person].[AnniversaryDate]
 , [Person].[LastBonusDate]
FROM [Person] 
WHERE [Person].[AnniversaryDate] > [Person].[LastBonusDate]
```

### Exists Predicate
```C#
var subPred = Predicates.Field<User>(u => u.Email, Operator.Eq, "someone@somewhere.com");
var existsPred = Predicates.Exists<User>(subPred);
var existingUser = cn.GetList<User>(existsPred , null, tran).FirstOrDefault();
```
