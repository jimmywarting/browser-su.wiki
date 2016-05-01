### Syntax 
```javascript
su.query({
    name: 'midi'
    sysex: false // Default false
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'midi',
    sysex: false // Default false
}).then(MIDIAccess => {
    // granted
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                                |
|-------------------------|----------------------------------------|
| RequestDeniedError      | User blocked access to midi            |
| RequestDismissedError   | User dismissed access to midi          |
