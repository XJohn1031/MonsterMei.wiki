### tf.nn.max_pool(value, ksize, strides, padding, name=None)
eg:mnist_inference中池化层：
>         with tf.name_scope('layer2-pool1'):
>             pool1 = tf.nn.max_pool(relu1, ksize=[1,2,2,1], strides=[1,2,2,1], padding='SAME')
第一个参数value：需要池化的输入，一般池化层接在卷积层后面，所以输入通常是feature map，依然是[batch, height, width, channels]这样的shape。在例子中就是卷积层使用relu1激活函数后的feature map。

第二个参数ksize：池化窗口的大小，取一个四维向量，一般是[1, height, width, 1]，因为我们不想在batch和channels上做池化，所以这两个维度设为了1

第三个参数strides：和卷积类似，窗口在每一个维度上滑动的步长，一般也是[1, stride,stride, 1]

第四个参数padding：和卷积类似，可以取'VALID' 或者'SAME'

返回一个Tensor，类型不变，shape仍然是[batch, height, width, channels]这种形式。

### 在mnist_inference中，池化层过滤器的边长为2，使用全0填充并且步长为2。在得到上一层28\*28\*32输入的矩阵之后，输出的张量为14\*14\*32的矩阵。

参数详解：转载原作者http://blog.csdn.net/mao_xiao_feng/article/details/53453926


