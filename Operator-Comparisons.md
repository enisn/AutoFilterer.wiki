# Operator Comparisons
Sometimes you may experience problems with database queries. All providers can not convert Linq to database query. Or just you may prefer use different operators with given parameter. So let's start:

- You have filter object like that:
```csharp
public class MyFilter : PaginationFilterBase
{
	public string Title { get; set; }
}
```

- And you want to use directly operator _(`==`, `!=`, `>`, `<`, `>=`, `<=`)_ comparison instead of `Equals()`, `Contains()` or something else methods.

- Just use `[OperatorComparison]` attribute with [OperatorType](/enisn/AutoFilterer/blob/master/src/AutoFilterer/Enums/OperatorType.cs) parameter.

```csharp
public class MyFilter : PaginationFilterBase
{
	[OperatorComparison(OperatorType.Equal)] // <-- This generates query with operator
	public string Title { get; set; }        // something like that: x => x.Title == "something"
}
```

- This attribute generates queries with exactly given operator.
For example when you use `OperatorType.Equal` this will generate query is 

`x => x.Title == "something"` 

But **StringFilterOptions** generates query as 

`x => x.Title.Equals("something", StringComparison.InvariantCultureIgnoreCase)`.

MongoDb doesn't support last one. So you can use **OperatorComparison** if you're using mongodb or something else which doesn't support `Equals` method.

---

# OperatorFilter
This filter includes some simple comparisons: 
`eq`, `not`, `gt`, `gte`, `lt`, `lte`

#### Implementation
Place **OperatorFilter<T>** to your Filter model:

```csharp
public class BookFilter : FilterBase
{
    public OperatorFilter<int> TotalPage { get; set; }
}
```

Use **ApplyFilter()** method as always:

```csharp
public IList<Book> GetBooks(BookFilter filter)
{
    return db.Books.ApplyFilter(filter).ToList();
}
```

#### Usage
- You can launch swagger document to see all arguments.

- Just try sample request like below to get books which has 300 pages at least.
`/books?totalPage.gte=300`

- And handler controller as always:

```csharp
[HttpGet]
public IActionResult Get([FromQuery]BookFilter filter)
{
    var result = db.Books.ApplyFilter(filter).ToList();
    return Ok();
}
```

## What is next?
You may also see:
- [StringFilter](StringFilter)