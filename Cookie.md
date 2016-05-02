Request Will parse document.cookie and return as objekt it will reject if cookies are disabled.

Watching for cookie state change is possible but not implemented yet. Mention it in a issue can make it higer priority.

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
