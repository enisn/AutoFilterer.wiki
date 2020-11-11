## Summary
Advanced queries allows to decide comparison type from client/request sender.
Check it out some examples:
- `/books?title.contains=thief`
- `/books?category.not=4`
- `/books?price.lte=15`

And amazing thing is you can combine:
`/books?title.contains=thief&category.not=4&price.lte=15` 

## Complex Types
AutoFilterer includes 3 complex-types built-in. They are **OperatorFilter<T>** and **Range<T>** for struct types and **StringFilter** for strings.

Also you may see:
 - [Range](Working-with-Range)
 - [OperatorFilter](OperatorFilter)
 - [StringFilter](StringFilter)
