# Summary
Autofilter supports related entities querying verison `1.1.0` and above. You can filter your One-to-Many, Many-To-Many or One-To-One related entities with nested **FilterBase** objects.

Let's make an sample.


# One-to-Many

- Entity class anatomy:
```csharp
pulic class Blog
{
    public string BlogId { get; set; }
    public int CategoryId { get; set; }
    public string Title { get; set; } 
    public ICollection<Comment> Comments { get; set; } // We'll work on this field
    public Category Category { get; set; }
}
pulic class Comment
{
    public string CommentId { get; set; }
    public string BlogId { get; set; }
    public string Language { get; set; }
    public string Message { get; set; } 
    public Blog Blog { get; set; }
}
```

- Let's create a dto to filter by `Language` property.

```csharp

pulic class BlogFilterDto : FilterBase
{
    public int? CategoryId { get; set; }
    public string Title { get; set; } 
    public CommentFilterDto Comments { get; set; } // Be careful, it's not a collection and same name with entity.
}
pulic class CommentFilterDto : FilterBase
{
    public string Language { get; set; }
    [StringFilterOptions(StringFilterOption.Contains)]
    public string Message { get; set; }
}
```

- You can send following requests to check result. No any include required for filtering! That's awesome!

    - `Blogs?Comments.Language=en`
    - `Blogs?comments.language=en&message=awesome`


# One-To-One
*To be added...*