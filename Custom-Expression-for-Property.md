# Custom Expression for Property
Sometimes one of your property can be used for filtering multiple properties of something special. So you can create your own attributes to make custom expression for your custom queries. Following entity models will be used in this document:

- Blog.cs
```csharp
pulic class Blog
{
    public string BlogId { get; set; }
    public int CategoryId { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }
    public bool IsPublished { get; set; }
    public virtual ICollection<Comment> Comments { get; set; }
    public virtual Author Author { get; set; } 
}
```
- Comment.cs
```csharp
pulic class Comment
{
    public string CommentId { get; set; }
    public string BlogId { get; set; }
    public string Language { get; set; }
    public string Message { get; set; } 
    public virtual Blog Blog { get; set; }
}
```
- Author.cs
```csharp
pulic class Author
{
    public string AuthorId{ get; set; }
    public string BlogId { get; set; }
    public DateTime RegisterDate { get; set; }
    public string FullName{ get; set; }
    public bool IsPremium { get; set; }
    public virtual Blog Blog { get; set; }
}
```
---

# Attributes
You can create your own attributes for your custom expression requirements. Create a class which inherits `FilteringOptionsBaseAttribute` class and override abstract methods. Let's make a sample. 
For example our `Search` property will search in Blog Title and Content.

- Create your filtering dto:
```csharp
public class SearchDto : FilterBase
{
    [FromQuery(Name = "q")]
    public string Search { get; set; }
}
```

- Then Create an attribute something like that:
```csharp
 public class BlogSearchAttribute : FilteringOptionsBaseAttribute
    {
        public override Expression BuildExpression(Expression expressionBody, PropertyInfo property, object value)
        {
            // Also means:  x => x.Title == "someValue" || x.Content == "someValue"
            return Expression.Or(
                    Expression.Equal(
                        Expression.Property(expressionBody, "Title"),
                        Expression.Constant(value)
                        ),
                    Expression.Equal(
                        Expression.Property(expressionBody, "Content"),
                        Expression.Constant(value)
                        )
                );
        }
    }
```

- Then go and place your attribute over your property:
```csharp
public class SearchDto : FilterBase
{
    [FromQuery(Name = "q")]
    [BlogSearchAttribute] // <-- Place here
    public string Search { get; set; }
}
```