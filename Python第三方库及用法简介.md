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





