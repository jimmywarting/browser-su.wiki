Tests if you can use key value storage (sometimes blocked in private mode or cookie is disabled) and calculate used storage. Nothing you can ask permission for.

### Syntax 
```javascript
su.query({
    name: 'localStorage' // or sessionStorage
}).then(status => {
    console.log(status) // {state, onchange}
    console.log(status.used) // Bytes used
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to localStorage    |
