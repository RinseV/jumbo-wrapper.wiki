## Functions
```typescript
getRecipeFromId(recipeId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<RecipeModel>
```
Returns a single recipe that matches the given recipe ID (if exists).

```typescript
getRecipesFromName(recipeName: string, options?: RecipeOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<RecipeModel[]>
```
Returns a list of recipes that match the given recipe name.

```typescript
getRecipesFromFilterId(filterId: number, options?: RecipeOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<RecipeModel[]>
```
Returns a list of recipes that match the given filter.

## Parameters
### RecipeOptions
```typescript
{
  offset?: number;
  limit?: number;
}
```
Allows you to limit the amount of recipes to retrieve, can also be used for general pagination.

## Interfaces
### RecipeModel
```typescript
{
  recipe: Recipe
}
```
Return object of all functions

### Recipe
```typescript
{
  data: RecipeData
}
```

### RecipeData
```typescript
{
  calories?: number
  cookingTime: number
  cookingTip?: string
  course?: string
  difficultyLevel?: string
  dishType?: string
  id: string
  imageInfo: ImageInfo
  ingredients?: Ingredient[]
  instructions?: string[]
  name: string
  numberOfPortions: number
  webUrl: string
}
```
The actual recipe data, see `src/recipe/recipeModel.ts` for more detail.
