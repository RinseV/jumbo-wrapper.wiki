### Welcome to the jumbo-wrapper wiki!

This package provides an easy way to interact with the [Jumbo](https://www.jumbo.com/) API, for instructions, please visit the [main page](https://github.com/RinseV/jumbo-wrapper) where you can find the most important info.

If you want more detail on specific functions, I'd recommend visiting the wiki page for that object.

## Example usage
You can initialize the client as follows:
```typescript
import { Jumbo } from 'jumbo-wrapper';

const jumbo = new Jumbo();
```

You can additionally provide some options through the constructor:
```typescript
const jumbo = new Jumbo({
  username: 'username',
  password: 'password'
});
```

Once created, you can use the functions as follows:
```typescript
const products = await jumbo.product().getProductsFromName('melk');
```

Make sure to use `async`/`await` for the functions!

## Advanced usage
The Jumbo object can be created with some extra options:
```typescript
{
  username?: string
  password?: string
  token?: string
  verbose?: boolean
  axiosConfig?: AxiosRequestConfig
  apiVersion?: number
}
```
You can provide your `username` and `password` (**NOTE**: currently not working) to authenticate. Alternatively, you can provide your access token. For more info, see [[Authentication|Authentication]]. You can log all outgoing requests in the console by setting `verbose` to `true`. You can also provide a custom Axios config (keep in mind that the Jumbo API requires TLSv1.2 in order to work). Lastly, you can provide a custom api versioning number, if you don't provide one, it will use the default.

Every single function can also be provided with additional request options in the form of extra queries or headers. These can be added via the `additionalRequestOptions` parameter as follows:
```typescript
const store = await jumbo.store().getStoresFromLongLat(
                {
                    long: 50,
                    lat: 4
                },
                {
                    headers: {
                        Connection: 'keep-alive'
                    },
                    query: {
                        distance: '15000'
                    }
                }
            );
```
The provided queries and headers will be merged with other queries and headers needed for the request.