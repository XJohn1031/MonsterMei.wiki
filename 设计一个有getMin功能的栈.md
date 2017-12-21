## 实现一个特殊栈，能返回栈里面的最小元素
## 要求pop、push、getMin的时间复杂度O(1)，空间复杂度无要求
## 方案:
实现两个栈，一个用来保存所有元素，一个用来保存每一步的最小元素，pop元素的时候同时pop
## python没有stack的实现，使用list反向弹出。从list头输入，从list尾输出，实现stack的功能
stack的push函数用list的append方法, stack的peek函数直接返回list的最后一个元素
>     stackMin = []
>     stackData = []
>     def push(stackMin, ele):
>         if len(stackMin)==0 :
>             stackMin.append(ele)
>         elif ele<= getMin(stackMin):
>             stackMin.append(ele)
>         else:
>             stackMin.append(getMin(stackMin))
>     def pop(stackData, stackMin):
>         if stackData is None:
>             return
>         else:
>             stackData.pop()
>             stackMin.pop()
>     def getMin(stackMin):
>         if stackMin:
>             return stackMin[stackMin.__len__() - 1]
>         return
>     if __name__ == "__main__":
>         n = input("input n :")
>         for i in range(0, int(n)):
>             b = input("input param:")
>             stackData.append(b)
>             push(stackMin, b)
>         print(stackMin) 