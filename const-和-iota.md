## const 和 iota 注意事项

1. const 定义一个常量

`const len int = 100`

2. 使用 const 定义一个枚举的时候，可以使用关键字 iota

const (

  BEIJING = iota   // iota = 0

  SHANGHAI         // iota = 1

  SHENZHEN         // iota = 2

  GUANGZHOU        // iota = 3

)

等于

const (
  BEIJING = 0

  SHANGHAI = 1

  SHENZHEN = 2

  GUANGZHOU = 3
)

