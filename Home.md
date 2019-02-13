Welcome to the MobileReceptionAtlas wiki!
## Todo
- Sending GPS data (in review)
- Fetching signal stength
- Sending signal strength data
- Receiving/saving data server-side

### Datastructure
```
{
    <UUID>: {
        location: {
            x: ,
            y: ,
        },
        signal: <number>,
        provider: <string>,
    }
}
```
### GraphQL
#### query
- getData
- getDataByProvider
- getDataByRadius

#### mutation
- storeData