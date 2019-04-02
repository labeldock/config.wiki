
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

### noImplicitReturns
```
//default
function():any{ return ''; }

//true is allow
function():any{}
```

### noImplicitAny
```
//default
function():string|number{}

//true is allow
function():any{}
```

### noImplicitThis
this의 타입을 명시적으로 지정해야함. true 이면 타입걱정 않함.

### noUnusedLocals
사용안한 지역변수 존재시 오류 여부. true 이면 오류 발생 안함.

### noUnusedParameters
사용안한 파라매터 존재시 오류 여부. true 이면 오류 발생 안함.

### removeComments
컴파일시 주석 삭제

### sourceMap
컴파일시 소스맵 생성

### target
코드의 ECMAScript 버전. esnext가 맘편함.

### module
코드의 모듈 스타일

### outDir
컴파일 파일 위치

### esModuleInterop



