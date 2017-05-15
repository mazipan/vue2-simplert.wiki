## Available Props
You can add props in `simplert` component, example : 
```html
<simplert isUseRadius=true
          isUseIcon=true
          ref="simplert"
          :simplertData=simplertData>
</simplert>
```

| Attribute         	        | Parameter             | Description                                        	|
|---------------------------	|-----------------------|---------------------------------------------------	|
| isUseRadius         	        | Boolean               | true : will use radius, false : not use radius     	|
| isUseIcon         	        | Boolean               | true : will use icon, false : not use icon         	|
| :simplertData         	| Object                | will set all data simplert needed                  	|
| ref                           | String                | child reference [read here]                      	|

## Available Methods
You can call available methods in `simplert` with `$ref`, example : 
```javascript
var obj = {
  isShown: true,
  title: 'test',
  message: 'message',
  type: 'success'
}
this.$refs.simplert.openSimplert(obj)
```

| Method Name                   | Parameter             | Description                                        	|
|---------------------------	|-----------------------|---------------------------------------------------	|
| closeOverlay                  | -                     |                                                	|
| closeSimplert                 | -                     | close simplert popup                                  |
| openSimplert         	        | Object                | open simplert popup with predifined object passed     |

## Object Simplert
```javascript
{
  title: 'test', //string
  message: 'message', //string
  type: 'success', //string type : info (default), success, warning, error
  colorBtn: '#eee' //hex color code
}
```

[read here]: https://vuejs.org/v2/guide/components.html#Child-Component-Refs