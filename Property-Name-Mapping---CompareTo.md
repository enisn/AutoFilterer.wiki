# Property Name Mapping
You may want to set which property from filter should be searched in which property in model. You can use `[CompareTo]` attribute to define property names in model.

### Compare to Multiple Entity Properies
- Property name/names can be defined via `CompareTo` attribute:

```csharp
public class BookFilter : FilterBase
{
    [CompareTo("Title","Author")] // <-- This filter will be applied to Title or Author.
    [StringFilterOptions(StringFilterOption.Contains)]
    public string Search { get; set; }
}
```

### Combination Type of Comparions
- You can define combination type between multiple parameters

```csharp
public class BookFilter : FilterBase
{
    [CompareTo("Title","Author", CombineWith = CombineType.And)] // <-- 'And'/'Or' can be set from here.
    [StringFilterOptions(StringFilterOption.Contains)]
    public string Search { get; set; }
}
```

### Using Multiple CompareTo
- You can define multiple CompareTo with different logics

```csharp
public class MultipleTypeCompareToAndComparisonFilter : FilterBase
{
    [CompareTo(typeof(ToLowerContainsComparisonAttribute), nameof(Book.Title))]
    // The 'CombineWith' parameter will be applied between itself and attribute before.
    [CompareTo(typeof(EndsWithAttribute), nameof(Book.Author), CombineWith = CombineType.And)]
    public string Search { get; set; }

    public class EndsWithAttribute : StringFilterOptionsAttribute
    {
        public EndsWithAttribute() : base(StringFilterOption.EndsWith, StringComparison.InvariantCultureIgnoreCase)
        {
        }
    }
}
```
This query will create something like that:
```csharp
db.Books.Where(x =>
                    x.Title.ToLower().Contains(filter.Search.ToLower())
                    && x.Author.EndsWith(filter.Search, StringComparison.InvariantCultureIgnoreCase));
```

