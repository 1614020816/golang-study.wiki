## 初见golang语法
`package main  // 在有main函数的文件中，一定要有main包`

`// import fmt  // 引入单个包`

`// import time  // 引入单个包`

`import (
    fmt
    time
)  // 引入多个包`

`函数的 '{' 必须要和函数名在同一行`
<img width="425" alt="image" src="https://user-images.githubusercontent.com/33151985/167669603-a2bb1c73-d8d5-4f80-97d1-e77ad4607efc.png">

`func main() {
	// 表达式后面可加';'，也可不加，建议不加
	fmt.Println('hello go!')
	time.Sleep(1 * time.Second)
}`