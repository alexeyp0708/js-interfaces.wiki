An example of direct inheritance.

```js
class MyInterface {
	method(){}
	method2(){}
	get react(){}
	set react(){}
}
let MyInterface.prototype.prop={
	types:'mixed'
};
MyInterface.isInterface=true;
MyInterface2 extends MyInterface{
/* redefine criteria MyInterface for "method2" */
	method2(){ 
		return:{types:['string',undefined]}
	}
	method3(){} 
	/* redefine criteria MyInterface for react (get) 
	- it is forbidden to declare if "get" is not declared in the parent interface*/
	get react(){} 
	
	/* redefine criteria MyInterface for react (set) 
	- it is forbidden to declare if "set" is not declared in the parent interface*/
	set react(){} 
}
MyInterface2.isInterface=true;
MyClass extends MyInterface2{
	/*Must be declared according to MyInterface*/
	method(){}
	
	/*Must be declared according to MyInterface*/
	method2(){
		return 'Hello';
	}
	
	/*Must be declared according to MyInterface2*/
	method3(){}
	
	/*Must be declared according to MyInterface2
		-forbidden to declare if "get" is not declared in the interface
	*/
	get react(){} 

	/*Must be declared according to MyInterface2
		-forbidden to declare if "set" is not declared in the interface
	*/
	set react(){}
}

/*Must be declared according to MyInterface*/
MyInterface.prototype.prop='Hello';
InterfaceManager.implementInterfaces(MyClass);
```