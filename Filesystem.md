When client block request for more storage space it never blocks, so it is treated as dismissed and you will be able to ask again. In fact whatever you press anything it will be a success. But we correct this behavior by looking if the quota match up to it demands and act accordingly. 

### Syntax 
```javascript
su.query({
    name: 'fs'
    storage: 'temporary' // or persistent
}).then(status => {
    console.log(status) // {state, onchange, fs, used, granted}
})

su.request({
    name: 'fs',
    storage: 'temporary' // or persistent
    quota: 1024 // How much storage you need, used when storage is persistent
}).then(result => {
    console.log(result) // {fs, used, granted}
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                       |
|-------------------------|-------------------------------|
| RequestDismissedError   | User dismissed access to fs   |
