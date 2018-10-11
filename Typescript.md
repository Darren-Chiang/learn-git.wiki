## Basic data type  
* boolean  
  `let isDone: boolean = false;`  
* number  
  `let decLiteral: number = 6;`  
* string  
  `let myName: string = 'Darren';`  
* void  
  ```
  function alertName(): void {
    alert('My name is Tom');
  }
  ```
* null and undefined  
  `let u: undefined = undefined;`  
  `let n: null = null;`
  undefined 类型的变量只能被赋值为 undefined，null 类型的变量只能被赋值为 null

* any  
  Allow assignment to any type.  

  Example: 
  * Error demonstration
    ```
    let myFavoriteNumber: string = 'seven';
    myFavoriteNumber = 7;
    ```  
  * Correct demonstration  
    ```
    let myFavoriteNumber: any = 'seven';
    myFavoriteNumber = 7;
    ```

## Generics  泛型
指在定义函数、接口或类的时候，不预先指定具体的类型，而在使用的时候再指定类型的一种特性。  
  
Example:  
函数 createArray，它可以创建一个指定长度的数组，同时将每一项都填充一个默认值
  ```
  function createArray(length: number, value: any): Array<any> {
      let result = [];
      for (let i = 0; i < length; i++) {
          result[i] = value;
      }
      return result;
  }

  createArray(3, 'x'); // ['x', 'x', 'x']
  ```  
  
这段代码编译不会报错，但是一个显而易见的缺陷是，它并没有准确的定义返回值的类型：
Array<any> 允许数组的每一项都为任意类型。但是我们预期的是，数组中每一项都应该是输入的 value 的类型。  
  
  ```
  function createArray<T>(length: number, value: T): Array<T> {
      let result: T[] = [];
      for (let i = 0; i < length; i++) {
          result[i] = value;
      }
      return result;
  }
  
  createArray<string>(3, 'x'); // ['x', 'x', 'x']
  ```  
在函数名后添加了 `<T>`，其中 `T` 用来指代任意输入的类型，在后面的输入 `value: T` 和输出 `Array<T>` 中即可使用了。

### 多个类型参数
When defining generics, you can define multiple type parameters at once.  
  
  ```
  function swap<T, U>(tuple: [T, U]): [U, T] {
      return [tuple[1], tuple[0]];
  }
  
  swap([7, 'seven']); // ['seven', 7]
  ```
  
### Generic Interface  
```
interface GenericIdentityFn {
    <T>(arg: T): T;
}

function identity<T>(arg: T): T {
    return arg;
}

let myIdentity: GenericIdentityFn = identity;
```  

### Generic Classes  
```
class GenericNumber<T> {
    zeroValue: T;
    add: (x: T, y: T) => T;
}

let myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function(x, y) { return x + y; };
```   

### Generic Constraints 泛型约束  
在函数内部使用泛型变量的时候，由于事先不知道它是哪种类型，所以不能随意的操作它的属性或方法。
  
Error demonstration:
  ``` 
  function loggingIdentity<T>(arg: T): T {
      console.log(arg.length);
      return arg;
  }

  // index.ts(2,19): error TS2339: Property 'length' does not exist on type 'T'.
  ```
  The above example, it not sure generic T has the length property  
  
我们可以对泛型进行约束，只允许这个函数传入那些包含 length 属性的变量。这就是泛型约束
  ```
  interface Lengthwise {
      length: number;
  }

  function loggingIdentity<T extends Lengthwise>(arg: T): T {
      console.log(arg.length);
      return arg;
  }
  ```
我们使用了 extends 约束了泛型 T 必须符合接口 Lengthwise 的形状，也就是必须包含 length 属性。  
 
此时如果调用 loggingIdentity 的时候，传入的 arg 不包含 length，那么在编译阶段就会报错了：  
`loggingIdentity(7);`  
  
Instead, we need to pass in values whose type has all the required properties:  
`loggingIdentity({length: 10, value: 3});`  

## Modules  

Introduction
Starting with ECMAScript 2015, JavaScript has a concept of modules. TypeScript shares this concept.   
模块在其自身的作用域里执行，而不是在全局作用域里；这意味着定义在一个模块里的变量，函数，类等等在模块外部是不可见的，除非你明确地使用export形式之一导出它们。 相反，如果想使用其它模块导出的变量，函数，类，接口等的时候，你必须要导入它们，可以使用import形式之一。  

### Export
Any declaration (such as a variable, function, class, type alias, or interface) can be exported by adding the export keyword.  

Example:  
  ```
  export interface StringValidator {
      isAcceptable(s: string): boolean;
  }
  export const numberRegexp = /^[0-9]+$/;

  export class ZipCodeValidator implements StringValidator {
      isAcceptable(s: string) {
          return s.length === 5 && numberRegexp.test(s);
      }
  }
  ```  
### Export statements  
Above example also can write loke this
  ```
  class ZipCodeValidator implements StringValidator {
      isAcceptable(s: string) {
          return s.length === 5 && numberRegexp.test(s);
      }
  }
  export { ZipCodeValidator };
  export { ZipCodeValidator as mainValidator };
  ```
  
### Import  
  ```
  import { ZipCodeValidator } from "./ZipCodeValidator";
  
  let myValidator = new ZipCodeValidator();
  ```  
Imports can also be renamed  
  ```
  import { ZipCodeValidator as ZCV } from "./ZipCodeValidator";
  let myValidator = new ZCV();
  ```

## Interface  
Example:  
```
interface Person {
    name: string;
    age: number;
}
```
  Correct  
  ```
  let tom: Person = {
      name: 'Tom',
      age: 25
  };
  ```  
  Error
  ```
  let tom: Person = {
      name: 'Tom'   
  };     // Error, age not exit
  ```  
  or
  ```  
  let tom: Person = {
      name: 'Tom',
      age: 25,
      faroeiteColor: 'red';    // Error
  };
  ```

## Optional Properties  
Example:  
```
interface Person {
    name: string;
    age?: number;
}
```
  Correct  
  ```
  let tom: Person = {
      name: 'Tom'
  };
  ```
  or
  ```
  let tom: Person = {
      name: 'Tom',
      age: 25
  };
  ```  

### Indexable Types  
Example:  
```
interface Person {
    name: string;
    age?: number;
    [propName: string]: any;
}
```  
Correct:  
```
let tom: Person = {
    name: 'Tom',
    gender: 'male'
};
```  
一旦定义了任意属性，那么确定属性和可选属性都必须是它的子属性
Error  
```
let tom: Person = {
    name: 'Tom',
    age: 25,
    gender: 'male'
};
```
