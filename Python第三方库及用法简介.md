## python库之数据分析

### Numpy

import numpy as np

1. 创建array：

a = np.array([0, 1, 2, 3, 4])

b = np.array((0, 1, 2, 3, 4))

c = np.arange(5)

d = np.linspace(0, 5, n)#将0-5区间等分为n-1份，并显示n个端点的值

e = np.zeros(n) / e = np.zeros_like(array_name)#创建全0数组

f = np.ones(n) / e = np.ones_like(array_name)#创建全1数组

g = np.empty(n) / e = np.empty_like(array_name)#创建空数组

h = np.eyes(n)#创建对角矩阵，对角线上元素全为1，其余元素为0；

'''numpy.eye(N,M=None,k=0,dtype=<class 'float'>,order='C):
N:行;  M:列;  k:对角线下标;  dtype:数据的类型;  order:是按照C语言的行优先还是Fortran的列优先.'''

i = np.identity(n)#创建对角方阵，对角线上元素全为1，其余元素为0

2.多维数组切片：

a = np.array([[11, 12, 13, 14, 15],
              [16, 17, 18, 19, 20],
              [21, 22, 23, 24, 25]
              [26, 27, 28 ,29, 30],
              [31, 32, 33, 34, 35]])

print(a[0, 1:4]) # >>>[12 13 14]

print(a[1:4, 0]) # >>>[16 21 26]

print(a[::2,::2]) # >>>[[11 13 15]
                  #     [21 23 25]
                  #     [31 33 35]]

print(a[:, 1]) # >>>[12 17 22 27 32]



花式索引：a[[5,3,-2]]选取a的5,3,-2行；选取矩形区域a[[5,3,-1],[:,[0,2,1]]]，还有一个方法是使用ix_它可以把两个一维数组转化成选取
方形区域的索引器，如:a[np.ix_[[5,3,-1],[0,2,1]]]，注意：花式索引
总是把数据复制到新的数组中

3.数组属性：

print(type(a)) # >>><class 'numpy.ndarray'>

print(a.dtype) # >>>int64

print(a.size) # >>>25

print(a.shape) # >>>(5, 5)

print(a.itemsize) # >>>8 '''这个数组的数据类型是int 64，一个int 64中有64位，一个字节中有8位，除以64除以8，你就可以得到它占用了多少字节，在本例中是8'''

print(a.ndim) # >>>2

print(a.nbytes) # >>>200

4.where 函数:

a = np.arange(0, 100, 10)

b = np.where(a < 50) 

c = np.where(a >= 50)[0]

print(b)  >>>(array([0, 1, 2, 3, 4]),)

print(c)  >>>[5 6 7 8 9]

np.where(condition,array1,array2):根据condition选取array1或者array2，返回一个新的array.

5.矩阵函数:

np.diag(array):以一维数组的形式返回方阵的对角线元素

np.diag([x,y,...]):将一维数组转化为方阵（非对角线元素为0）

np.dot(array1,array2):两个矩阵内积

np.trace(array):计算对角线元素的和

6.排序函数:

np.sort(array):排序，返回副本

np.unique(array):返回array中的元素，排除重复元素后并进行排序

np.interesect1d(a1,a2):返回两者的交集并排序

np.union1d(a1,a2):返回两者的并集并排序

np.setdiff1d(a1,a2):返回两者的差

np.setxor1d(a1,a2):返回两者的对称差

7.一元计算函数：# 若不是对array的运算，则对array中的每一个元素进行运算

np.abs():计算绝对值;   np.fabs():计算绝对值;   np.mean():求平均值;   np.sqrt():计算每个元素的0.5次方;   np.square():计算x的二次方;   np.exp():计算e的x次方;   np.sign:计算正负号(1:正,0:0;-1:负);   np.ceil():计算大于等于该值的最小整数;   np.floor():计算小于等于该值的最大整数;   np.rint():四舍五入;   np.modf():将数组的整数部分和小数部分分别返回;  

8.多元计算函数:

np.add(ndarray, ndarray):相加

np.subtract(ndarray, ndarray):相减

np.multiply(ndarray, ndarray):乘法

np.divide(ndarray, ndarray):除法

np.floor_divide(ndarray, ndarray):除法取整舍弃余数

np.power(ndarray, ndarray):幂运算

np.mod(ndarray, ndarray):求模

np.maximum(ndarray, ndarray):求最大值

np.fmax(ndarray, ndarray):求最大值（忽略NaN）

np.minimun(ndarray, ndarray):求最小值

np.fmin(ndarray, ndarray):求最小值（忽略NaN）

np.greater(ndarray, ndarray):大于

np.greater_equal(ndarray, ndarray):大于等于

np.less(ndarray, ndarray):小于

np.less_equal(ndarray, ndarray):小于等于

np.equal(ndarray, ndarray):等于

np.not_equal(ndarray, ndarray):不等于

np.logical_and/or/not:逻辑与或非

9.计算函数：

a.mean():求平均值;   a.sum():求和;   a.cumsum():累加;      a.cumprod():累乘;   a.std():方差;   a.var():标准差;   a.max():最大值;   a.min():最小值;   a.argmax():最大值索引;   a.argmin():最小值索引;   a.any():是否至少有一个True;   a.all():是否全部为True;

10.

### Pandas

### SciPy

## python库之数据可视化

### Matplotlib

### Seaborn

### Mayavi

## python之文本处理

### PyPDF2

### NLTK

### Python_docx

## python之机器学习

### Scikit—learn

### TensorFlow

### MXNet

## python之网络爬虫

### Requests

### Scrapy

### pyspider

## Web信息提取

### Beautiful Soup

### Re

### Python-Goose

## Web之网站开发

### Django

### Pyramid

### Flask

## Python网络应用开发

### WeRoBot

### aip(百度ai开放平台接口)

### MyQR

## Python库之图形用户界面

### PyQt5

### wxPython

### PyGObject

## Python库之游戏开发

### PyGame

### Panda3D

### cocos2d

## python库之虚拟现实

### VR Zero

### pyovr

### Vizard

## python库之图形艺术

### Quads

### ascii_art

### turtle





