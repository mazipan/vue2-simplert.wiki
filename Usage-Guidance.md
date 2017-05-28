## Import Simplert from node_modules
You need run `npm install vue2-simplert --save` first, then import `simplert` to your component like
```javascript
import Simplert from 'vue2-simplert'
```

## Refer Simplert to components
```javascript
<script>
export default {
   components: {Simplert}
};
</script>
```

## Template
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

## Open Simplert
```javascript
let obj = {
   title: 'Custom Function',
   message: 'Click close to trigger custom function',
   type: 'info',
   onClose: this.onClose
}
this.$refs.simplert.openSimplert(obj)
```