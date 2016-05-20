Web push is cool, but it it requires a few calls to get permission and i know for certain that you are going to want to have the {endpoint, key, auth} after you got permission so this makes it a bit easier in the end 

### Syntax 
```javascript
su.query({
    name: 'push'
    // userVisibleOnly: true <-- optional default to true, since nothing else is supported yet
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'push'
}).then(subscription => {
    console.log(subscription) // {endpoint, key, auth}
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to push            |
| RequestDismissedError   | User dismissed access to push          |
| RequestMissingError     | requires a service worker to be running|
