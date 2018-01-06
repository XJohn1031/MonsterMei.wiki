# Anaconda的下载
**大坑！！**
用windows的时候非常要小心这些东西，一般对windows都非常不友好！！！
刚开始用的Anaconda-5.0.1的64位版，出现问题
failed to create menu[此处贴上知乎大牛的解决方案](https://www.google.com.hk/search?q=anaconda+failed+to+create+menu&oq=anaconda+fail&aqs=chrome.0.69i59j69i57j69i61l3j0.8115j0j7&sourceid=chrome&ie=UTF-8)
但是大牛们的解决方案并没有解决我的问题！！！
每次都安装半个小时，到最后failed to create menu心态爆炸
### 解决过程1：
怀疑是以前python3.6.2的版本问题，在Anaconda自动创建系统变量的时候和已经安装的python环境冲突。
将python卸载之后让Anaconda自动添加环境变量，还是failed to create menu。
### 解决过程2：
在failed to create menu之后，cd到Anaconda路径执行python .\lib\_nsis.py mkmenus(创建目录命令)
输出allusers is Ture，期望输出: 一堆successfully....
### 解决过程3: 
将python3.6.2删除，由于tensorflow只支持python3.5，所以下载python3.5.4版本，安装之后不选择Anaconda自动创建环境变量，还是failed to create menu
## 最终解决方案
在bt上下载Anaconda4.2.0版本，安装时选择All user以及Anaconda自动创建环境变量。最后安装还是failed to create menu，用解决过程2试过一边，成功创建！！！
### 经验：少用最新版。
# 在Anaconda中安装tensorflow[贴一个教程](http://blog.csdn.net/u010858605/article/details/64128466)
注意在Anaconda Prompt中创建tensorflow的环境时一定要选择python=3.5
## 在运行Anaconda Navigator时出现错误:()
!!!!!!!!!!!!!!!!!!!!!!!!!!
# GG
还是得重来一遍(手动微笑)