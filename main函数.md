## 初见golang语法
`package main  // 在有main函数的文件中，一定要有main包`

`// import fmt  // 引入单个包`

`// import time  // 引入单个包`

`import (
    fmt
    time
)  // 引入多个包`

`func main() {

   fmt Println('hello go!')

   time.Sleep(1 * time.Second)

}`