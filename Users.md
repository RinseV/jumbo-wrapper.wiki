## Functions
**All of these functions require the user to be logged in**
```typescript
getMyInfo(additionalRequestOptions?: AdditionalRequestOptions): Promise<UserModel>
```
Returns info from the current user.

## Interfaces
### UserModel
```typescript
{
  address: Address
  allowProfiling: boolean
  birthdayMS: number
  email: string
  firstName: string
  gender: string
  identifier: string
  lastName: string
  permissions: Permissions
  phoneNumber: PhoneNumber
  socialListOptin: boolean
  store: Store
  suffix: string
  type: string
}
```
Return object of the function, see `src/user/userModel.ts` for more detail.