Request Will parse document.cookie and return as object. It will reject if cookies are disabled.

Watching for cookie state change is possible but not implemented yet. Mention it in a issue can make it higher priority.

It will create & remove a iframe When querying third party cookie make sure CSP enables this.

### Syntax 
```javascript
su.query({
    name: 'cookie',
    thirdParty: false // set to true to detect if third party cookie is enabled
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
| RequestDeniedError      | User denied access to cookie           |
