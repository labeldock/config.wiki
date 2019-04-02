
### strictPropertyInitialization
```ts
class foo(){
  // allow false
  @Prop() bar:string;
  // allow true
  @Prop() bar:string = "1";
}
```

### resolveJsonModule
```ts
// true is working
import fooJSON from './foo.json';
```

### allowJS
```ts
// true is working
import foo from './foo.js';
```

### experimentalDecorators
```ts
// true is working
@Component({}) class foo {}
```

### esModuleInterop

### sourceMap

### noImplicitAny

