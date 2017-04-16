### Tips for Deep Learning
#### Three Steps
1.    Network Structure(函数集)
2.    Learning Target(拟合度)
3.    Learning -> Pick the best function(选择最佳)

#### Applications
1.    Speech Recognition
2.    Handwritten Recognition
3.    Dialogue System
4.    Image Recognition
5.    Spam Filtering
6.    Document Classification

#### Neural Network
\\[
Z=a_1w_1+...a_kw_k+...+a_nw_n + b = \sum_{i=0}^{N}a_iw_i \tag{1}
\\]

\\[\
\sigma(Z) = a \tag{2}
\\]

\\[
\sigma(Z) = \frac{1}{1+e^{-z}} \tag{4}
\\]

1.    不同的连接导致不同的网络结构
2.    每个神经元由不同的权重和误差,即参数
3.    类型

#### Fully Connect Feedforward Network
1.    Network is a function.Input vector,output vector
2.    Given parameters $$$\theta$$$, define a function
3.    Given network structure, define a function set
4.    Deep means many hidden layers

#### Matrix Operation
![](http://img.hb.aicdn.com/90b5e8d766026e6399e9b56a76a106a2c6bcd11e4594-JDtF9G_fw658)

![](http://img.hb.aicdn.com/b1b0edcfd162881d0cdecdba08e0ca3a0f355c9a51dc-mBULcC_fw658)

#### Output Layer(Option)


#### Learning Targer
1.    The learning target is defined on the training data.
2.    A good function should make the loss of all examples as small as possible.
3.    Total Loss $$$L=\sum_{r=1}^{R}l_r$$$

#### Gradient Descent

![](http://img.hb.aicdn.com/74db6f43d69159c9c847d2b6dc87f4fe308c4d00564c-6g9alB_fw658)

1.    Pick an initial value for $$$w$$$
2.    Compute $$$\frac{\partial{L}}{\partial{w}},if \frac{\partial{L}}{\partial{w}}  \gt 0\ then\ increase\ w;\ else\ decrease\ w$$$
3.    Update $$$w \leftarrow w - \eta\frac{\partial{L}}{\partial{w}}; \eta\ is\ called\ learning\ rate$$$ 
4.    Repeat until $$$\frac{\partial{L}}{\partial{w}}$$$ is approximately small
5.    剃度下降从来不会保证获取全局最小

![](http://img.hb.aicdn.com/60a013c66a1169cb43253be72c063f69f60779b64220-yFhUyZ_fw658)


#### Backpropagation 反向传播

![](http://img.hb.aicdn.com/58e22934175a7a6ae68303ae8453f54c616578cd579e-Tb6RTB_fw658)


### Tips for Training DNN
*    TensorFlow
*    theano
*    keras


### Variants of Neural Networks
*    Convolutional Neural Network(CNN)(for image)
*    Recurrent Neural Network(RNN)(Neural Network with Memory)
*    Long Short-term Memory(LSTM)


#### [CNN](http://mp.weixin.qq.com/s/kbHzA3h-CfTRcnkViY37MQ)
1.    Lenet(1986)
2.    Alexnet(2012)
3.    GoogleNet(2014)
4.    VGG(2014)
5.    Deep Residual Learning(2015)


### References

[DL2017](http://speech.ee.ntu.edu.tw/~tlkagk/courses_MLDS17.html)

[ML2017](http://speech.ee.ntu.edu.tw/~tlkagk/courses_ML17.html)