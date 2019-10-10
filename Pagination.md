# Working with Pagination
- Just inherit your Dto from `PaginationFilter` instead of FilterBase:


```csharp
//		Inherit from PaginationFilterBase
public class BlogFilterDto : PaginationFilterBase<Blog>
{
    public int? CategoryId { get; set; }
    public Range<int> Priority { get; set; }
    public string Title { get; set; }
    public bool? IsPublished { get; set; }
    public Range<DateTime> PublishDate { get; set; }
}
```

- And One more thing is required to apply paginations: **Ordering By**

```csharp
public class BlogsController : ControllerBase
{
    [HttpGet]
    public IActionResult Get([FromQuery]BlogFilterDto filter)
    {
        using(var db = new MyDbContext())
        {
            // You just need to apply an ordering before calling ApplyFilterTo() method
            var blogList = db.Blogs.OrderByDescending(o => o.PublishDate).ApplyFilter(filter).ToList();
            return Ok(blogList);
        }
    }
}
```

- You can use `page` and `perPage` querystring parameters with all other parameters:
  - `/Blogs?page=2`
  - `/Blogs?perPage=10`
  - `/Blogs?perPage=10&page=2`
  - `/Blogs?perPage=2&page=3&priority.min=3&title=h`
***