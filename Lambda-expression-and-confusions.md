* `val a = (i:Int) => i * i`
* `def b = (i:Int) => i * i`

Q ? What is the difference between keeping lambda expression in the val and def.
A : 
When you assign lambda expression to val , you can only call the lambda expression using that reference (a)
But in the case of def you are creating function which return the function as return at the last line

`def b = {`
`(i:Int) => i * i`
`}`

One more advantage is you can get another set of parameter for the b's function and can have some other statement in the b's function block

`def b(i:Int)={`
	`if (i > 0) `
	   `(j:Int)=>i * j`
`}`

`val a={`
	`//if (i > 0) This condition check is not possible with function`
	`(j:Int)=>i * i`
`}`
`Console.println(a(10)) `
`//a() is not going to return any function when it has negative value`
`Console.println(a(-10))`

result : 100

`Console.println(b(10)) `
`//a() is not going to return any function when it has negative value`
`Console.println(b(-10))`

