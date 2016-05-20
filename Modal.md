Why is there a permission for modals? Well, the user can block modal's in two ways so, you kind of need a permission for it so it falls in to this library

1. If you spam them a lot
2. Or if it runs in a sandboxed iframe

We detect if this are blocked by checking if the code runtime was halted or if it has a sandbox restriction (not every time we can be sure of it). If it continues instantly then there is no way a user could have read it - therefor it must be blocked
A user can also dismiss a prompt dialog so we throw a RequestDismissedError then

### Syntax 
```javascript
su.query({
    name: 'modal'
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'modal',
    modal: 'alert', // prompt or confirm
    body: 'text to show in the modal',
    value: 'only used for prompt default value'
}).then(result => {
    // prompt resolves to input value
    // confirm resolves to boolean
    console.log(result)
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to modal           |
| RequestDismissedError   | User dismissed access to modal         |

