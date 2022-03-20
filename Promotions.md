## Functions
```typescript
getPromotionsFromStore(storeId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<PromotionModel>
```
Returns all promotions from the given store.

## Interfaces
### PromotionModel
```typescript
{
  tabs: Tab[];
}
```
The result of `getPromotionsFromStore`.

### Tab
```typescript
{
  periods: Period[];
  title: string;
  type: string;
}
```

### Period
```typescript
{
  sections: Section[];
  endDateTime?: string;
  startDateTime?: string;
  title?: string;
}
```

### Section
```typescript
{
  description: string;
  promotions: Promotion[];
  title: string;
  displayFromDate?: string;
  endDate?: string;
}
```

### Promotion
```typescript
{
  description: string
  enablePromoAssistance: boolean
  fromDate: number
  id: string
  label: string
  name: string
  offline: boolean
  offlineText: string
  priceInformation: string
  promotionImage: PromotionImage
  stickerBadges: any[]
  summary: string
  tags: Tag[]
  toDate: number
  uuid: string
  validityPeriod: string
  badgeImage?: PromotionImage
}
```