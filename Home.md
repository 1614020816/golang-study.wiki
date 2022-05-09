## 四种常见变量声明和多变量声明
1. 第一种声明方式

`var a int  // 不赋值默认为0`

2. 第二种声明方式

`var a int = 100`

3. 第三种声明方式

`var a = 100  // 自动推断类型`

4. 第四种声明方式

`a := 100;  // 只适用于函数内声明，不能用于全局声明变量`

打印数据

`//打印值

 fmt Println("a = ", a)
`

`// 打印值 
 
fmt Println("a = ", a)`

`// 打印类型 

fmt Printf("type of a = %T\n", a)`

## 多变量声明方式
1. 

`var a, b int = 100, 200`

2. 

`var a, b = 100, 'abcd'`

3. 

`var （
    a int = 100,
    b bool = false
）`