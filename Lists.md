## Functions
```typescript
getMyLists(additionalRequestOptions?: AdditionalRequestOptions): Promise<ListQueryModel>
```
**Requires authentication** Returns all of the lists from the user.

```typescript
getListFromId(listId: string, additionalRequestOptions?: AdditionalRequestOptions): Promise<ListModel>
```
Returns a single list that matches the given list ID (if exists).

```typescript
getListsByName(listName: string, options?: ListOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<ListQueryModel>
```
Returns a list of lists that match the given name (category).

```typescript
getPopularLists(options?: ListOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<ListQueryModel>
```
Returns a list of all the popular lists.

```typescript
getItemsFromList(listId: string, options?: ListOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<ListItemsModel>
```
Returns items from the given list.

```typescript
getMySmartLists(additionalRequestOptions?: AdditionalRequestOptions): Promise<PublicListsModel>
```
**Requires authentication** Returns all "smart lists" (last purchased) of the current user.

```typescript
getMyFollowedLists(additionalRequestOptions?: AdditionalRequestOptions): Promise<PublicListsModel>
```
**Requires authentication** Returns all lists currently followed by the current user.

```typescript
isFollowingList(listId: string, additionalRequestOptions?: AdditionalRequestOptions): Promise<boolean>
```
**Requires authentication** Returns true if the current user is following the given list (ID).

```typescript
followList(listId: string, additionalRequestOptions?: AdditionalRequestOptions): Promise<void>
```
**Requires authentication** Makes the current user follow the given list.

```typescript
unfollowList(listId: string, additionalRequestOptions?: AdditionalRequestOptions): Promise<void>
```
**Requires authentication** Makes the current user unfollow the given list.

## Parameters
### ListOptions
```typescript
{
  offset?: number
  limit?: number
}
```
Can be used for basic pagination.

## Interfaces
### ListQueryModel
```typescript
{
  items: ListModel[]
  total: number
}
```
Return value of functions that don't require authorization and return multiple lists

### ListModel
```typescript
{
  followerCount: number
  hasReachedProductLimit: boolean
  id: string
  isPublic: boolean
  labels: any[]
  productImages: PrimaryView[][]
  title: string
  totalProducts: number
  type: string
  userID: string
}
```
Data for a single list created by a user, see `src/list/listModel.ts` for more detail.