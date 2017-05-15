## Available Props
| Attribute         	        | Parameter             | Description                                        	|
|---------------------------	|-----------------------|---------------------------------------------------	|
| isUseRadius         	        | Boolean               | true : will use radius, false : not use radius     	|
| isUseIcon         	        | Boolean               | true : will use icon, false : not use icon         	|
| :simplertData         	| Object                | will set all data simplert needed                  	|

## Available Methods
| Method Name                   | Parameter             | Description                                        	|
|---------------------------	|-----------------------|---------------------------------------------------	|
| closeOverlay                  | -                     |                                                	|
| closeSimplert                 | -                     | close simplert popup                                  |
| openSimplert         	        | Object                | open simplert popup with predifined object passed     |

## Object Simplert
```
{
  title: 'test', //string
  message: 'message', //string
  type: 'success', //string type : info (default), success, warning, error
  colorBtn: '#eee' //hex
}
```