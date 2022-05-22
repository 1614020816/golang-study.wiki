## 变量的结构pair

1. 结构

![image](https://user-images.githubusercontent.com/33151985/169691294-2bfe58ce-1602-475e-8a03-5ba5d79b58b1.png)

2. 每个变量都有一个pair，清楚的知晓每个变量的pair，对我们编码有很大的帮助

## reflect 包

1. reflect.ValueOf(): 用来获取输入参数接口中的数据的值，如果接口为空则返回0

2. reflect.TypeOf(): 用来获取输入参数接口中的数据的类型，如果接口为空则返回nil

<img width="781" alt="image" src="https://user-images.githubusercontent.com/33151985/169691430-28188c4e-9ee8-413c-9268-2cd734c1751b.png">

## 结构体标签

1. 写法

<img width="448" alt="image" src="https://user-images.githubusercontent.com/33151985/169698188-d0d1a034-2b31-4749-8774-70b5d229fdb6.png">

2. 固定解析

<img width="595" alt="image" src="https://user-images.githubusercontent.com/33151985/169698200-a9bb6f85-54cc-4b1d-a449-9d7551edca99.png">

3. 在json中的应用

* 使用json注释结构体的元素

<img width="511" alt="image" src="https://user-images.githubusercontent.com/33151985/169699104-9d4e7a01-d01e-4918-93d8-c762751a6499.png">

* 将结构体解码为json

<img width="862" alt="image" src="https://user-images.githubusercontent.com/33151985/169699135-77dbfa90-ade4-4963-8f1a-ade22f30ac80.png">

* 将json编码为结构体

<img width="692" alt="image" src="https://user-images.githubusercontent.com/33151985/169699198-3864b3fd-3c2b-4191-99cf-f0c7200e2fd1.png">
