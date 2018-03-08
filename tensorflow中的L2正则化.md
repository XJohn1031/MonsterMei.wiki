L2正则化是一种减少过拟合的方法，在损失函数中加入刻画模型复杂程度的指标。假设损失函数是J(θ)，则优化的是J(θ)+λR(w)，R(w)=∑i=0n|wi2|。

正则化参数λ的选择
λ是一个超参数，λ越大，就表示规则项要比模型训练误差更重要，也就是相比于要模型拟合我们的数据，我们更希望我们的模型能满足我们约束的Ω(w)的特性。但泛化性能并不是λ的简单的函数，它具有很多的局部最大值，而且它的搜索空间很大。 
因此调参时，一是尝试很多的经验值，二是通过分析我们的模型来选择。即在训练之前，我们大概计算下这时候的loss项的值是多少？Ω(w)的值是多少？然后针对他们的比例来确定我们的λ，这种启发式的方法会缩小我们的搜索空间。另外一种最常见的方法就是交叉验证Cross validation。 

对L2，λ越大，由梯度下降公式可得，θj衰减得越快；L2圆的半径越小，最后求得代价函数最值时各参数也会变得很小

>         regularizer = tf.contrib.layers.l2_regularizer(REGULARIZATION_RATE)

>         fc1_weights = tf.get_variable(
>             "weight", [nodes, FC_SIZE],
>             initializer=tf.truncated_normal_initializer(stddev=0.1)
>         )
>         if regularizer != None:
>             tf.add_to_collection('losses', regularizer(fc1_weights))
