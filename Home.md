Welcome to the MobileReceptionAtlas wiki!
## Todo
- Device GPS coordinates (in review)
- Sending GPS/signal data
- Receiving/saving data server-side
- Add *Back* button when viewing the map (instead of button *View map*) (in review)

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