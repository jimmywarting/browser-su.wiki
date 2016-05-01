### Syntax 
```javascript
su.query({
    name: 'notifications'
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'notifications'
}).then(() => {
    // Granted
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to notifications   |
| RequestDismissedError   | User dismissed access to notifications |
