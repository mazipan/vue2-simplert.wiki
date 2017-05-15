## Import Simplert from node_modules
You need run `npm install vue2-simplert --save` first, then import `simplert` to your component like
```javascript
import Simplert from 'vue2-simplert/src/app/simplert.vue'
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
```html
<simplert isUseRadius=true
          isUseIcon=true
          ref="simplert"
          :simplertData=simplertData>
</simplert>
```

## Open Simplert
```javascript
let obj = {
   title: 'Custom Function',
   message: 'Click close to trigger custom function',
   type: 'info',
   colorBtn: '#00b35e',
   onClose: this.onClose
}
this.$refs.simplert.openSimplert(obj)
```