## Functions

```typescript
getProductFromId(productId: string, additionalRequestOptions?: AdditionalRequestOptions): Promise<ProductModel>
```
Returns a single product that matches the given product ID (if it exists)

```typescript
getProductsFromName(productName: string, options?: ProductOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<ProductModel[]>
```
Returns a list of products that match the given product name.

## Parameters
### ProductOptions
```typescript
{
  offset?: number;
  limit?: number;
  filters?: ProductFilter;
  sort?: ProductSortOptions;
}
```
Allows you to filter the products from `getProductsFromName` on diet and allergen restrictions as well as sort them.

### ProductFilter
```typescript
{
  diet?: ProductDietFilter[];
  allergens?: ProductAllergenFilter[];
  other?: number[];
}
```
Diets can be picked from the ``ProductDietFilter`` enum, allergens from the ``ProductAllergenFilter`` enum. Any other filters can also be applied by providing an additional list of numbers corresponding to the filter (you might need to reverse engineer the API if you want to find more filters). Any allergens specified will be **excluded** from the results.

## Enums
### ProductSortOptions
```typescript
{
  POPULAR,
  PRICE_ASC,
  PRICE_DESC,
  ALPHAB_ASC,
  ALPHAB_DESC,
  PER_WEIGHT_MEASURE
}
```
These are all available options to sort products by.

### ProductDietFilter
```typescript
{
  Bio,
  LactoseIntolerant,
  Vegan,
  GlutenIntolerant,
  NoAddedSugar,
  NoAddedSalt,
  Vegetarian,
  LowFat,
  LowSugar,
  NoSugar,
  NoFat,
  FatPoor,
  Halal,
  Kosher
}
```
These are all of the available diet filters you can use to filter products on diets, some of them are crudely translated form Dutch ("Bio" = organic).

### ProductAllergenFilter
```typescript
{
  Lactose,
  Gluten,
  Diary,
  Milk,
  Soy,
  Peanuts,
  Nuts,
  Wheat,
  Eggs
}
```
These are all of the available allergen filters you can use to **exclude** allergens from products.

## Interfaces
### ProductModel
```typescript
{
  product: Product
}
```
Return object of both functions.

### Product
```typescript
{
  data: ProductData
}
```

### ProductData
```typescript
{
  id: string
  title: string
  quantityOptions: QuantityOption[]
  prices: Prices
  available: boolean
  productType: string
  crossSellSKUList: any[]
  quantity: string
  imageInfo: ImageInfo
  badgesToDisplay: BadgesToDisplay
  badge: LeftTop
  stickerBadges: string[]
  topLevelCategory: string
  topLevelCategoryId: string
  nixProduct: boolean
  hasRelatedProducts: boolean
  nutritionalInformation: NutritionalInformation[]
  detailsText: string
  regulatedTitle: string
  allergyText: string
  nutritionalClaimInfo: string
  healthClaimInfo: string
  ingredientInfo: IngredientInfo[]
  allergyInfo: AllergyInfo
  usageAndSafetyInfo: UsageAndSafetyInfo
  additiveInfo: AdditiveInfo
  brandInfo: BrandInfo
}
```
The actual product data, see `src/product/productModel.ts` for more detail.
