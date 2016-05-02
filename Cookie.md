### Syntax 
```javascript
su.query({
    name: 'cookie'
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'cookie'
}).then(cookies => {
    console.log(cookies) // returns all cookies as key/val object
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError   | User denied access to cookie          |
