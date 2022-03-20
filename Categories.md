## Functions
```typescript
getCategoryFromId(categoryId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<CategoryModel>
```
Returns a single category that matches the given category ID (if exists)

## Interfaces
### CategoryModel
```typescript
{
  categories: Categories
}
```
Return object of function.

### Categories
```typescript
{
  data: CategoryData[]
}
```

### CategoryData
```typescript
{
  id: string
  subCategoriesCount: number
  title: string
}
```