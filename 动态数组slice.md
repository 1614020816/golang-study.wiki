## 数组和动态数组的区别

1. 定义方式

* 普通数组

`array := [10]int{1, 2, 3, 4}    // 固定数组长度`

* 动态数组

`array := []int{1, 2, 3, 4}      // 不会固定数组长度`

2. 传参方式

* 普通数组

`func printArray(array [10]int)   // 长度固定且是值拷贝`

* 动态数组

`func printArray(array []int)     // 长度不固定且是指针传递，不同元素长度的动态数组形参一致`

3. 修改元素

* 普通数组

`array[0] = 100   // 使用函数中的形参修改不会影响原数组：值拷贝`

* 动态数组

`array[0] = 100   // 使用函数中的形参修改会影响原数组：指针传递`

## slice 的四种声明方式

1. 声明slice是一个切片，并且初始化，默认值是1， 2， 3. 长度len是3

`slice := []int{1, 2, 3}`

2. 声明slice是一个切片，但是并没有给slice分配空间

`var slice1 []int`

* 使用的时候需要使用make给slice开辟空间

`slice = make([]int, 3)`

3. 声明slice是一个切片, 同时给slice分配空间，3个空间，初始值是0

`var slice []int = make([]int, 3)`

4. 声明slice是一个切片, 同时给slice分配空间，3个空间，初始值是0，通过 := 推导出slice是一个切片

`slice := make([]int 3)`