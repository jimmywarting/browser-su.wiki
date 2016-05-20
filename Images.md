Simple test to see if user is blocking image, nothing you can request permission for.

### Syntax 
```javascript
su.query({
    name: 'image'
}).then(permission => {
    console.log(permission) // {state, onchange}
    console.log(permission.permission) // granted or denied
})
```

### Exceptions


none