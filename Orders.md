## Functions
**All of these functions require the user to be logged in**
```typescript
getMyOrderById(orderId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<OrderModel>
```
Returns a single order that matches the given order ID (if exists and authorized).

```typescript
getMyOrders(options?: OrderOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<OrderModel[]>
```
Returns a list of the current user's orders.

```typescript
getMyLatestOrder(additionalRequestOptions?: AdditionalRequestOptions): Promise<OrderModel>
```
Returns the most recent order from the current user.

```typescript
getMyOrdersByStatus(status: OrderStatus, additionalRequestOptions?: AdditionalRequestOptions): Promise<OrderModel[]>
```
Returns a list of orders whose status match the given status.

```typescript
getMyRelevantOrders(additionalRequestOptions?: AdditionalRequestOptions): Promise<OrderModel[]>
```
Returns a list of the user's relevants orders (includes shipping time).

## Parameters
### OrderOptions
```typescript
{
  offset?: number
  limit:? number
}
```
Can be used for basic pagination.

## Enums
### OrderStatus
```typescript
{
  Processing,
  Open,
  ReadyToDeliver,
  Completed
}
```
All possible order statuses for orders, can use ``getMyOrdersByStatus`` to filter your orders on a certain status.

## Interfaces
### OrderModel
```typescript
{
  order: Order
}
```
Return object of all functions

### Order
```typescript
{
  data: OrderData
}
```

### OrderData
```typescript
{
  created: number
  delivery: DeliveryDate
  id: string
  leftToPay?: Price
  numberOfCrates?: number
  numberOfPlasticBags?: number
  orderCutOffDate: Date
  orderProducts?: OrderProduct[]
  paymentMethod?: string
  payments?: Payment[]
  pickedUp?: number
  prices?: OrderPrice | OrderQueryPrice
  shipping?: ShippingDate
  status: string
  storeID?: string
  type: string
}
```
The actual order data, see `src/order/orderModel.ts` for more detail. All dates in either `shipping` or `delivery` will already have been converted to `Date` objects for easier use.