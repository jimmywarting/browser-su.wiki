Checking if pointer lock was a success is not so trivial task. you need to listen to for DOM event, can't detect if it was blocked or dismissed easily, We solve this

### Syntax 
```javascript
su.query({
    name: 'pointerlock',
    element: DomElm // required
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'pointerlock',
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
| RequestDeniedError      | User blocked access to pointerlock     |
| RequestDismissedError   | User dismissed access to pointerlock   |