+++
title = "关于《Neural Networks and Deep Learning》中的公式整理(持续更新)"
date = "2019-03-28"

[taxonomies]
categories = ["机器学习"]
tags = ["读书笔记", "神经网络", "深度学习", "数学", "感知机", "反向传播", "梯度下降"]
+++

## 前言

最近在看Michael Nielsen的《Neural Networks and Deep Learning》，想整理下里面的一些公式帮助记忆，顺便还可以随取随用。

注意:正文章节按照原文章节整理分布，并且我有意没有删掉公式序号，方便查找。

## 公式整理

### 感知机

感知机工作原理:

{% <inkmill.math> %}
\begin{align} \text{output} = \begin{cases} 0 & \text{if } \sum_j w_j x_j \leq \text{ threshold} \\ 1 & \text{if } \sum_j w_j x_j > \text{ threshold} \end{cases} \tag{1}\end{align}
{% </inkmill.math> %}

{% <inkmill.math> %}
\begin{align} \text{output} = \begin{cases} 0 & \text{if } w\cdot x + b \leq 0 \\ 1 & \text{if } w\cdot x + b > 0 \end{cases} \tag{2}\end{align}
{% </inkmill.math> %}

### Sigmoid神经元

sigmoid函数(sigmoid function):

{% <inkmill.math> %}
\begin{align} \sigma(z) \equiv \frac{1}{1+e^{-z}} \equiv \frac{1}{1+\exp(-\sum_j w_j x_j-b)}. \tag{3}\end{align}
{% </inkmill.math> %}

关于σ函数的平滑属性的神经元输出改变量:

{% <inkmill.math> %}
\begin{equation} \Delta \text{output} \approx \sum_j \frac{\partial \text{output}}{\partial w_j} \Delta w_j + \frac{\partial \text{output}}{\partial b} \Delta b \tag{5}\end{equation}
{% </inkmill.math> %}

### 通过梯度下降法学习参数

平方代价函数/均方误差/MSE:

{% <inkmill.math> %}
\begin{align} C(w,b) \equiv \frac{1}{2n} \sum_x | y(x) - a|^2. \tag{6}\end{align}
{% </inkmill.math> %}

其他形式有:

{% <inkmill.math> %}
\begin{align} C = \frac{1}{2n} \sum_x |y(x)-a^L(x)|^2, \tag{26}\end{align}
{% </inkmill.math> %}

速度变化量:

{% <inkmill.math> %}
\Delta v \equiv (\Delta v_1, \Delta v_2)^T
{% </inkmill.math> %}

梯度向量:

{% <inkmill.math> %}
\begin{align} \nabla C \equiv \left( \frac{\partial C}{\partial v_1}, \frac{\partial C}{\partial v_2} \right)^T. \tag{8}\end{align}
{% </inkmill.math> %}

代入学习率的速度变化量:

{% <inkmill.math> %}
\begin{align} \Delta v = -\eta \nabla C, \tag{10}\end{align}
{% </inkmill.math> %}

代价函数变化量:

{% <inkmill.math> %}
\begin{align} \Delta C \approx \frac{\partial C}{\partial v_1} \Delta v_1 + \frac{\partial C}{\partial v_2} \Delta v_2 \approx \nabla C \cdot \Delta v = -\eta |\nabla C|^2. \tag{7、9}\end{align}
{% </inkmill.math> %}

{% <inkmill.math inline={true}> %}v{% </inkmill.math> %}移动公式:

{% <inkmill.math> %}
\begin{align} v \rightarrow v’ = v -\eta \nabla C. \tag{11}\end{align}
{% </inkmill.math> %}

神经网络中的梯度下降:

{% <inkmill.math> %}
\begin{equation} w_k \rightarrow w_k' = w_k-\eta \frac{\partial C}{\partial w_k} \tag{16}\end{equation}
{% </inkmill.math> %}

{% <inkmill.math> %}
\begin{equation} b_l \rightarrow b_l' = b_l-\eta \frac{\partial C}{\partial b_l}. \tag{17}\end{equation}
{% </inkmill.math> %}

随机梯度下降（SGD）中的平均 {% <inkmill.math inline={true}> %}\nabla C_x{% </inkmill.math> %} :

{% <inkmill.math> %}
\begin{align} \frac{\sum_{j=1}^m \nabla C_{X_{j}}}{m} \approx \frac{\sum_x \nabla C_x}{n} = \nabla C \tag{18}\end{align}
{% </inkmill.math> %}

SGD中的梯度下降:

{% <inkmill.math> %}
\begin{equation} w_k \rightarrow w_k' = w_k-\frac{\eta}{m} \sum_j \frac{\partial C_{X_j}}{\partial w_k} \tag{20}\end{equation}
{% </inkmill.math> %}

{% <inkmill.math> %}
\begin{equation} b_l \rightarrow b_l' = b_l-\frac{\eta}{m} \sum_j \frac{\partial C_{X_j}}{\partial b_l} \tag{21}\end{equation}
{% </inkmill.math> %}

### 一个基于矩阵的快速计算神经网络输出的方法

从第{% <inkmill.math inline={true}> %}l−1{% </inkmill.math> %}层的第{% <inkmill.math inline={true}> %}k{% </inkmill.math> %}个神经元到第{% <inkmill.math inline={true}> %}l{% </inkmill.math> %}层的第{% <inkmill.math inline={true}> %}j{% </inkmill.math> %}个神经元的连接的权重: {% <inkmill.math inline={true}> %}w_{jk}^l{% </inkmill.math> %}

第{% <inkmill.math inline={true}> %}l{% </inkmill.math> %}层第{% <inkmill.math inline={true}> %}j{% </inkmill.math> %}个神经元的偏置: {% <inkmill.math inline={true}> %}b^l_j{% </inkmill.math> %}

第{% <inkmill.math inline={true}> %}l{% </inkmill.math> %}层的第{% <inkmill.math inline={true}> %}j{% </inkmill.math> %}个神经元的激活值: {% <inkmill.math inline={true}> %}a^l_j{% </inkmill.math> %}

激活值 {% <inkmill.math inline={true}> %}a^l_j{% </inkmill.math> %} 公式:

{% <inkmill.math> %}
\begin{align} a^{l}_j = \sigma\left( \sum_k w^{l}_{jk} a^{l-1}_k + b^l_j \right) \tag{23}\end{align}
{% </inkmill.math> %}

其矩阵形式为:

{% <inkmill.math> %}
\begin{align} a^{l} = \sigma(w^l a^{l-1}+b^l).\tag{25}\end{align}
{% </inkmill.math> %}

第{% <inkmill.math inline={true}> %}l{% </inkmill.math> %}层神经元的加权输入(weighted input):

{% <inkmill.math> %}
z^l_j= \sum_k w^l_{jk} a^{l-1}_k+b^l_j
{% </inkmill.math> %}

其矩阵形式:

{% <inkmill.math> %}
z^l \equiv w^l a^{l-1}+b^l
{% </inkmill.math> %}

### 关于代价函数的两个假设

代价函数的第一假设形式:

{% <inkmill.math> %}
C=\frac{1}{n} \sum_x C_x
{% </inkmill.math> %}

第二假设中单一训练样本{% <inkmill.math inline={true}> %}x{% </inkmill.math> %}的二次代价:

{% <inkmill.math> %}
\begin{align} C_x = \frac{1}{2} |y-a^L|^2 = \frac{1}{2} \sum_j (y_j-a^L_j)^2 \tag{27}\end{align}
{% </inkmill.math> %}

### Hadamard积

{% <inkmill.math> %}
(s \odot t)_j = s_j t_j
{% </inkmill.math> %}

### 反向传播背后的四个基本等式

{% <inkmill.math inline={true}> %}l{% </inkmill.math> %}层的{% <inkmill.math inline={true}> %}j{% </inkmill.math> %}神经元的错误量(error):{% <inkmill.math inline={true}> %}\delta^l_j{% </inkmill.math> %}

错误量定义:

{% <inkmill.math> %}
\begin{align} \delta^l_j \equiv \frac{\partial C}{\partial z^l_j} \tag{29}\end{align}
{% </inkmill.math> %}

输出层中关于错误量{% <inkmill.math inline={true}> %}\delta^L{% </inkmill.math> %}的等式(BP1):

{% <inkmill.math> %}
\begin{align} \delta^L_j = \frac{\partial C}{\partial a^L_j} \sigma’(z^L_j) \tag{BP1}\end{align}
{% </inkmill.math> %}

BP1的矩阵形式:

{% <inkmill.math> %}
\begin{align} \delta^L = (a^L-y) \odot \sigma’(z^L). \tag{30}\end{align}
{% </inkmill.math> %}

依据下一层错误量{% <inkmill.math inline={true}> %}\delta^{l+1}{% </inkmill.math> %}获取错误量{% <inkmill.math inline={true}> %}\delta^l{% </inkmill.math> %}的矩阵形式(BP2):

{% <inkmill.math> %}
\begin{align} \delta^l = ((w^{l+1})^T \delta^{l+1}) \odot \sigma’(z^l) \tag{BP2}\end{align}
{% </inkmill.math> %}

网络的代价函数相对于偏置的改变速率的等式(BP3):

{% <inkmill.math> %}
\begin{align} \frac{\partial C}{\partial b^l_j} = \delta^l_j \tag{BP3}\end{align}
{% </inkmill.math> %}

BP3的简略式:

{% <inkmill.math> %}
\begin{align} \frac{\partial C}{\partial b} = \delta \tag{31}\end{align}
{% </inkmill.math> %}

网络的代价函数相对于权重的改变速率的等式(BP4):

{% <inkmill.math> %}
\begin{align} \frac{\partial C}{\partial w^l_{jk}} = a^{l-1}_k \delta^l_j \tag{BP4}\end{align}
{% </inkmill.math> %}

BP4的简略式:

{% <inkmill.math> %}
\begin{align} \frac{\partial C}{\partial w} = a_{\rm in} \delta_{\rm out} \tag{32}\end{align}
{% </inkmill.math> %}

