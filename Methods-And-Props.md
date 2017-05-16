## Available Props
You can add props in `simplert` component, example : 
```html
<simplert isUseRadius=true
          isUseIcon=true
          ref="simplert">
</simplert>
```

| Attribute         	        | Value Type            |Default Value| Description                          	|
|---------------------------	|-----------------------|-------------|--------------------------------------	|
| isUseRadius         	        | Boolean               | false       | true : will use radius, false : not use radius     	|
| isUseIcon         	        | Boolean               | false       | true : will use icon, false : not use icon         	|
| ref                           | String                | -           | child reference, [read here]                      	|

## Available Methods
You can call available methods in `simplert` with `this.$refs.simplert.someMethod()`, example : 
```javascript
var obj = {
  isShown: true,
  title: 'test',
  message: 'message',
  type: 'success',
  colorBtn: '#00b35e',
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
  colorBtn: '#00b35e', //string -- hex color code (default: #068AC9)
  onClose: this.onClose //function -- when close triggered
  customCloseBtnText: '', //string -- close button text
  customCloseBtnClass: '', //string -- custom class fro button close
  customClass: '', //string -- custom class in simplert div
  customIconUrl: '' //string -- custom url custom image icon
}
```

[read here]: https://vuejs.org/v2/guide/components.html#Child-Component-Refs