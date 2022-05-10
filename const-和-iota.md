## const 和 iota 注意事项

1. const 定义一个常量

`const len int = 100`

2. 使用 const 定义一个枚举的时候，可以使用关键字 iota

`const (`

`  BEIJING = 10 * iota   // iota = 0`

`  SHANGHAI         // iota = 1`

`  SHENZHEN         // iota = 2`

  `GUANGZHOU        // iota = 3`

`)`

等于

`const (`

  `BEIJING = 0`

  `SHANGHAI = 10 * 1`

  `SHENZHEN = 10 * 2`

  `GUANGZHOU = 10 * 3`

`)`

<img width="522" alt="image" src="https://user-images.githubusercontent.com/33151985/167676499-2c784979-5069-407f-9088-31b7bc61e8fe.png">

`iota 只能配合 const() 使用, 只有在 const 中进行累加效果`

