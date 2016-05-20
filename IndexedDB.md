You need permission for indexedDB sometimes especially if you are going to use persistent storage in firefox.
It can also be blocked by disabled cookie or private mode [caniuse#2505](https://github.com/Fyrd/caniuse/issues/2505)

### Syntax 
```javascript
su.query({
    name: 'indexedDB',
    storage: undefined // (optional) persistent or temporary (only for Firefox)
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'indexedDB',
    storage: undefined // (optional) persistent or temporary (only for Firefox)
}).then(result => {
    // got into fullscreen
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                              |
|-------------------------|--------------------------------------|
| RequestDeniedError      | User blocked access to indexedDB     |
| RequestDismissedError   | User dismissed access to indexedDB   |