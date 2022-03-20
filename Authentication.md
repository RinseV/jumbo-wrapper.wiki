**NOTE**: Authentication using username/password is currently not working, for more info, see [here](https://github.com/RinseV/jumbo-wrapper/issues/1)

## Options
### Username, password
To authenticate with username and password, you can simply create a Jumbo object as follows:
```typescript
const jumbo = new Jumbo({ username, password });
```
I'd recommend to put your username and password into an `.env` file and then to initialize the object with your environment variables.

### Token
Since the username / password authentication is currently not working, you can use your access token to authenticate instead:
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
