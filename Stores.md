## Functions
```typescript
getStoreFromId(storeId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<StoreModel>
```
Returns a single store that matches the given store ID (if exists).

```typescript
getStoresFromLongLat(options: StoreOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<StoreModel[]>
```
Returns a list of stores that are located near the given longitude and latitude.

## Parameters
### StoreOptions
```typescript
{
  long: number
  lat: number
  distance?: number
  offset?: number
  limit?: number
}
```
Allows you to specify a longitude and latitude coordinates as well as a maximum distance. Can also be used for pagination.

## Interfaces
### StoreModel
```typescript
{
  store: Store
}
```
Return object of both functions

### Store
```typescript
{
  data: StoreData
}
```

### StoreData
```typescript
{
  id: string
  complexNumber: string
  name: string
  type: string
  streetAddress: string
  cityName: string
  zipCode: string
  longitude: number
  latitude: number
  newLocation: boolean
  isLastOrderStore: boolean
  openingTimes: OpeningTime[]
  phoneNumber: string
  facilities: string[]
}
```
The actual store data, see `src/store/storeModel.ts` for more detail.

