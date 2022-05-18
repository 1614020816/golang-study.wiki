## map的三种申明方式

1. 第一种申明方式: 先声明空map，再去开辟数据空间

`var myMap1 map[int]string`

`myMap1 = make(map[int]string, 10)` 

`myMay1[1] = "map"`

2. 第二种申明方式：直接make开辟空间，使用的时候初始化

`myMap2 := make(map[int]string)`

`myMay2[1] = "map"`

3. 第三种申明方式：直接make开辟空间，并且定义初始化

`myMap2 := make(map[int]string){
    1: "map"
}`

## map 的基本操作

定义完成一个map之后

1. 添加

`map[1] = "js"`

2. 遍历: 遍历出map的键值对

`for key, value := range map {}`

3. 修改

`map[1] = "html"`

4. 删除

`delete(map, 1)`

* map作为参数传到函数中的时候，传递的是map的指针，只想内存地址，在函数中操作map之后会影响原来的map