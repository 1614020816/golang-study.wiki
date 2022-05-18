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