**NOTE**: Authentication using username/password is currently not working, for more info, see [here](https://github.com/RinseV/jumbo-wrapper/issues/1)

## Options
You can authenticate using either your username / password combination (**NOTE**: not working) or by providing your access token.
### Username, password (NOT WORKING)
To authenticate with username and password, you can simply create a Jumbo object as follows:
```typescript
const jumbo = new Jumbo({ username, password });
```
I'd recommend to put your username and password into an `.env` file and then to initialize the object with your environment variables.

### Token
As an alternative, you can use your access token to authenticate instead:
```typescript
const jumbo = new Jumbo({ token });
```
Your access token should not expire. Again, I'd recommend to put this token in an `.env` file somewhere and import it that way.

## Usage
Once authenticated, you'll be able to access your user, orders and lists:
```typescript
const user = await jumbo.users().getMyInfo();
const orders = await jumbo.orders().getMyOrders();
const lists = await jumbo.list().getMyLists();
```
