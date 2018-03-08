### tf.nn.conv2d(input, filter, strides, padding, use_cudnn_on_gpu=None, name=None)

eg：
>         with tf.variable_scope('layer1-conv1'):
>             conv1_weights = tf.get_variable(
>                 "weight", [CONV1_SIZE, CONV1_SIZE, NUM_CHANNELS, CONV1_DEEP],
>                 initializer=tf.truncated_normal_initializer(stddev=0.1)
>             )
>             conv1_biases = tf.get_variable(
>                 "bias", [CONV1_DEEP],initializer=tf.truncated_normal_initializer(0.0)
>             )
>             conv1 = tf.nn.conv2d(input_tensor, conv1_weights, strides=[1,1,1,1], padding='SAME')
>             relu1 = tf.nn.relu(tf.nn.bias_add(conv1, conv1_biases))
其中第一个参数input：指需要做卷积的输入图像，它要求是一个Tensor，具有[batch, in_height, in_width, in_channels]这样的shape，具体含义是[训练时一个batch的图片数量, 图片高度, 图片宽度, 图像通道数]，注意这是一个4维的Tensor，要求类型为float32和float64其中之一。
可见在mnist_train中，    
>         x = tf.placeholder(tf.float32,
>                            [BATCH_SIZE,
>                             mnist_infernece.IMAGE_SIZE,
>                             mnist_infernece.IMAGE_SIZE,
>                             mnist_infernece.NUM_CHANNELS],
>                            name='x-input')
输入数据placeholder格式就是tf.nn.conv2d需要的input参数。

第二个参数filter：相当于CNN中的卷积核，它要求是一个Tensor，具有[filter_height, filter_width, in_channels, out_channels]这样的shape，具体含义是[卷积核的高度，卷积核的宽度，图像通道数，卷积核个数]，要求类型与参数input相同，有一个地方需要注意，第三维in_channels，就是参数input的第四维。

第三个参数strides：卷积时在图像每一维的步长，这是一个一维的向量，长度4

第四个参数padding：string类型的量，只能是"SAME","VALID"其中之一，这个值决定了不同的卷积方式，SAME表示全0填充，VALID表示不填充。

参数详解：转载原作者http://blog.csdn.net/mao_xiao_feng/article/details/53444333
