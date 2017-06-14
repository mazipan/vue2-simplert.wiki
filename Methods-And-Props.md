## Available Props
You can add props in `simplert` component, example : 
for below version v0.1.0, use : 
```html
<simplert isUseRadius=true
          isUseIcon=true
          ref="simplert">
</simplert>
```
from v0.1.0 we change `isUseRadius` to `useRadius` and `isUseIcon` to `useIcon` and change default to TRUE.
```html
<simplert useRadius=true
          useIcon=true
          ref="simplert">
</simplert>
```

| Attribute         	        | Value Type            |Default Value| Description                          	|
|---------------------------	|-----------------------|-------------|--------------------------------------	|
| isUseRadius (**REMOVED in v0.1.0**) | Boolean            | false | true : will use radius, false : not use radius     	|
| isUseIcon (**REMOVED in v0.1.0**) | Boolean              | false | true : will use icon, false : not use icon         	|
| useRadius         	        | Boolean               | true | true : will use radius, false : not use radius     	|
| useIcon         	        | Boolean               | true | true : will use icon, false : not use icon         	|
| ref                           | String                | -           | child reference, [read here]                      	|

## Available Methods
You can call available methods in `simplert` with `this.$refs.simplert.someMethod()`, example : 
```javascript
var obj = {
  isShown: true,
  title: 'test',
  message: 'message',
  type: 'success',
  onClose: this.onClose
}
this.$refs.simplert.openSimplert(obj)
```

| Method Name                   | Parameter             | Description                                        	|
|---------------------------	|-----------------------|---------------------------------------------------	|
| closeOverlay                  | -                     |                                                	|
| closeSimplert                 | -                     | close simplert popup                                  |
| openSimplert         	        | Object                | open simplert popup with predifined object passed     |

## Object Parameter Simplert
```javascript
{
  title: 'test', //string -- title alert
  message: 'message', //string -- message alert
  type: 'success', //string -- type : info (default), success, warning, error
  customClass: '', //string -- custom class in simplert div
  customIconUrl: '', //string -- custom url custom image icon
  customCloseBtnText: '', //string -- close button text
  customCloseBtnClass: '', //string -- custom class for close button
  onClose: this.onClose, //function -- when close triggered
  useConfirmBtn: false, //boolean -- using confirm button
  customConfirmBtnText: '', //string -- confirm button text
  customConfirmBtnClass: '', //string -- custom class for confirm button
  onConfirm: this.onConfirm, //function -- when confirm button triggered
  disableOverlayClick: false, //boolean -- set to true if you want disable overlay click function
  hideAllButton: false //boolean -- set to true if you want hide all button
}
```

[read here]: https://vuejs.org/v2/guide/components.html#Child-Component-Refs