(Early stage of Screen Capturing) using [Firefox addon](https://addons.mozilla.org/en-US/firefox/addon/enable-screen-capturing/) and [Chrome Extension](https://chrome.google.com/webstore/detail/screen-capturing/ajhifddimkapgcifgcodmmfdlknahffk). Will be changing a bit later on but are mostly going to be backward compatible with only minor bug fixes. Or if the w3c spec [decide something else for the permission name](https://github.com/w3c/mediacapture-screen-share/issues/28) or the browser starts to support screen capturing natively then it might be a major change

This takes away a lot of differences so be happy 😃 

### Syntax 
```javascript
su.query({
    name: 'screen'
}).then(status => {
    console.log(status) // {state, onchange}
})

su.request({
    name: 'screen'
}).then(stream => {
    console.log(Geoposition)
} err => {
    console.log(err) 
})
```

### Exceptions


| name                    | message                           |
|-------------------------|-----------------------------------|
| RequestDismissedError   | User dismissed access to screen   |