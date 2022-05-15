## defer

表示当前函数在执行最后，在结束之前出发的一种机制

`defer fmt.Println("mian end")` 

### defer 的执行顺序

* defer 是压栈执行，所以会先入栈，再出栈，先执行最后的 defer，依次向上

<img width="541" alt="image" src="https://user-images.githubusercontent.com/33151985/168477027-d0a65057-e60c-4779-b6e3-1df571287793.png">

### defer 和 return 顺序

* return 是先于 defer 执行