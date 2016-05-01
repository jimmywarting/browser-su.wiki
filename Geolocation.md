When you dismiss a request in chrome it will appear in the url like if it where blocked and it's (in the top window) but we detect this and create a new hidden iframe to ask for permission again when you request next time

### Syntax 
```javascript
su.query({
    name: 'geolocation'
}).then(status => {
    console.log(status) // {state: 'granted|prompt|denied|unknown', onchange: null}
})

su.request({
    name: 'geolocation',
    timeout: 5000 // Optional
}).then(Geoposition => {
    console.log(Geoposition)
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to geolocation     |
| RequestDismissedError   | User dismissed access to geolocation   |
| RequestTimeoutError     | Timeout expired                        |
| RequestUnavailableError | Position is unavailable                |
