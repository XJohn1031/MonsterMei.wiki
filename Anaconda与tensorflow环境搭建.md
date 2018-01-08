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


# OK,所有问题都解决了，成功装上了Anaconda和Tensorflow(事实证明，还是用最新版的好)
## Anaconda的解决方案:
官方的5.0.1版本不行就换一个5.0.1版本，此处是在bt上下载的英文版，之前是中文版。
### 这里的解决方法我也不确定，可以试一下，是把以前java的环境变量classpath和path删除了，发现装完之后确实path的路径加上的是python的，之后path中的参数被修改成python的了，如果教程中解决不了，可以尝试一下这个方案
注意Anaconda在下载之后需要更新一下一些包:conda update --all，看看教程里面的用镜像下载速度会快
创建tensorflow环境的时候一定要注明python=3.5，命令为: conda create -n tensorflow python=3.5 
然后使用activate tensorflow激活tensorflow环境

## 使用Anaconda安装Tensorflow：
网上有很多教程，但是还是遇到了很多问题，贴几个[教程](http://blog.csdn.net/u010858605/article/details/64128466)，
# 划重点！！！Tensorflow需要python3.5.X版本，如果不是的话，在import tensorflow的时候会报错
### 推荐：最好还是去[官方](https://www.tensorflow.org/install/install_windows?hl=zh-cn)看教程，虽然对windows确实不太友好，但还是能用的。教程里面那些可能不是最新的目前最新的是1.4.0，很多教程里面都是1.0.1
CPU版本的命令：pip install --ignore-installed --upgrade tensorflow 

**安装好之后进行测试，这里要注意可能会出现一些错误让你以为没安装成功(手动微笑)**
不要使用系统的cmd命令测试！！！
### 这里有两种测试方法：
1. 使用Anaconda prompt 进入tensorflow的环境(activate tensorflow)，然后用python命令进入python
2. 使用Anaconda Navigator(用管理员方式打开) 打开Environments选择tensorflow，点击绿色小箭头open with python

然后
>     import tensorflow as tf
>     hello = tf.constant('Hello, TensorFlow!')
>     sess = tf.Session()
>     print(sess.run(hello))
第三步sess = tf.Session()的时候输出了一个Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX AVX2，我还以为又失败了，发现是一个CPU支持不编译使用二进制文件(没懂)

最后输出 'Hello, TensorFlow!'
OK了，坑很多，这些东西对windows都不太友好，Tensorflow安装失败的时候多试几次，别怕麻烦了。
