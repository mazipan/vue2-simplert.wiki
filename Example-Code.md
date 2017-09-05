All code example using same HTML template : 
```html
<simplert :useRadius="true"
          :useIcon="true"
          ref="simplert">
</simplert>
```

## Table of Contents

1. [Information Alert](#information-alert)
2. [Success Alert](#success-alert)
3. [Error Alert](#error-alert)
4. [Warning Alert](#warning-alert)
5. [Alert Without Title](#alert-without-title)
6. [Alert With HTML Content](#alert-with-html-content)
7. [Alert With Custom Close Text](#alert-with-custom-close-text)
8. [Alert With Custom Close Class](#alert-with-custom-close-class)
9. [Alert With Custom Close Function](#alert-with-custom-close-function)
10. [Alert With Custom Class](#alert-with-custom-class)
11. [Alert With Custom Icon](#alert-with-custom-icon)
12. [Alert With Confirm Button](#alert-with-confirm-button)
13. [Alert With Confirm Button Custom Text](#alert-with-confirm-button-custom-text)
14. [Alert With Confirm Button Custom Class](#alert-with-confirm-button-custom-class)
15. [Alert With Confirm Button Function](#alert-with-confirm-button-function)
16. [Alert With Disable Overlay Click](#alert-with-disable-overlay-click)
17. [Alert With No Button Show](#alert-with-no-button-show)
18. [Alert With onOpen Function](#alert-with-onopen-function)
19. [Alert With close X](#alert-with-close-x)


## Information Alert
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info'
}
this.$refs.simplert.openSimplert(obj)
```

## Success Alert
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'success'
}
this.$refs.simplert.openSimplert(obj)
```

## Error Alert
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'error'
}
this.$refs.simplert.openSimplert(obj)
```

## Warning Alert
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'warning'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert Without Title
```javascript
let obj = {
    message: 'Alert Message',
    type: 'info'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With HTML Content
```javascript
let obj = {
    title: 'Alert Title',
    message: '<span style="color:red;">I am HTML</span>',
    type: 'info'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Custom Close Text
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    customCloseBtnText: 'I am Close Button'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Custom Close Class
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    customCloseBtnClass: 'btn-warning'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Custom Close Function
```javascript
let closeFn = function() {
    alert("I am Closed")
}
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    onClose: closeFn
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Custom Class
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    customClass: 'popup-custom-class'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Custom Icon
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    customIconUrl: 'https://cdn2.iconfinder.com/data/icons/social-productivity-line-art-1/128/face-sad-512.png'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Confirm Button
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    useConfirmBtn: true
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Confirm Button Custom Text
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    useConfirmBtn: true,
    customConfirmBtnText: 'OK'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Confirm Button Custom Class
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    useConfirmBtn: true,
    customConfirmBtnClass: 'btn-warning'
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Confirm Button Function
```javascript
let confirmFn = function() {
    alert("I am Confirmed")
}
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    useConfirmBtn: true,
    onConfirm: confirmFn
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Disable Overlay Click
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    disableOverlayClick: true
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With No Button Show
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    hideAllButton: true
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With onOpen Function
```javascript
let openFn = function() {
    alert("I am Confirmed")
}
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    onOpen: openFn
}
this.$refs.simplert.openSimplert(obj)
```

## Alert With Close X
```javascript
let obj = {
    title: 'Alert Title',
    message: 'Alert Message',
    type: 'info',
    showXclose: true
}
this.$refs.simplert.openSimplert(obj)
```