# Troubleshooting Guide

## Using Expressions instead of Func

##### Problem:

* DbQuery extensions have overridden methods that either accept Funcs or Expressions. **DO NOT USE** Funcs.
* Testing has shown that performance decreases 10000x when using Funcs. 
* Database calls that would normally take 1 to 3 milliseconds will take 10 to 12 seconds using Funcs.

* Do not change to:

```
#!c#
Select<TDataType, TResultType>(Func<TDataType, TResultType> selector)
```

##### Solution:

* Do not use Funcs. Leave as:

```
#!c#
Select<TDataType, TResultType>(Expression<Func<TDataType, TResultType>> selector)
```


## Unicode Support

##### Problem:

* By default, queries are generated with unicode support. When performing comparisons against string values, EF generates queries with the unicode flag as: 
    * WHERE columnname = N'value'

##### Solution:

* If possible, in your database change the culprit column type to nvarchar
* Or add the following to your Context class:

```
#!c#
        protected override void OnModelCreating(DbModelBuilder modelBuilder)
        {
            modelBuilder.Entity<PersonEntity>().Property(d => d.PersonName).IsUnicode(false);
            base.OnModelCreating(modelBuilder);
        }
```

## I Need a Composite Key

##### Problem:

* Code first does not provide attributes for entity classes to specifiy composite keys
    * The [Key] attribute can only be applied to a single property

##### Solution:

* Add the following to your context class' OnModelCreating method:

```
#!c#
modelBuilder.Entity<PersonEntity>().HasKey(d => new { d.FirstName, d.LastName });
```

or to your Entity class:

```
#!c#
[Key, Column(Order = 0)]
public int Id { get; set; }

[Key, Column(Order = 1)]
public int Id2 { get; set; }
```

## Context Properties or Direct Registration of Entities

##### Question:

* I never access properties on the DbContext, whey do i need create them?

##### Answer:

* You don't. In the OnModelCreating method, you can register entities and configure them at the same time.
* Additionally, the GenericDbContext class allows for a context to be created with automatic entity registration.
    * You don't actually have to create any new classes to being accessing data this way, but it is harder to test and un-injectable with most containers.