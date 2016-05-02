Request permission to use fullscreen

### Syntax 
```javascript
su.query({
    name: 'fullscreen'
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'fullscreen',
    element: DomNode // Required
}).then(result => {
    // got into fullscreen
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to fullscreen     |