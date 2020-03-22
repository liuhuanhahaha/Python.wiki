## numpy
### 数组创建函数
|函数|说明|
|:-------|:-------------|
|array|将输入数据（列表，元组，数组或者其他序列类型）转换为ndarray，要么显示指定dtype，要么推断出dtype。默认直接复制输入数据|
| asarray | 将输入转换为ndarray，如果输入时ndarray就不进行复制|
| arrange | 类似于内置的range，但返回的是一个ndarray，而不是列表 |
| ones、ones_like | 根据指定的形状创建一个全一数组，ones_like以另一个数组作为参数，并根据其形状和dtype创建一个全1数组|
| zeros、zeros_like | 与上行差不多，全0 |
| empty、empty_like | 创建新数组，但是只分配内存空间，但不填充任何值 |
| eye、identity | 创建一个正方的N*N单位矩阵（对角线为1，其余为0）|


## numpy的数据类型
| 类型 | 类型代码 | 说明 |
|:------|:------|:------|
|int8,uint8|i1,u1|有符号的8位和无符号的8位（1个字节）|
|int16,uint16|i2,u2|有符号和无符号的16位（2个字节）|
|int32,uint32|i4,u4|有符号和无符号的32位（4个字节）|
|int64,uint64|i8,u8|有符号和无符号的64位（8个字节）|
|float16|f2|半精度浮点数|
|float32|f4/f|标准的单精度浮点数|
|float64|f8/d|标准的双精度浮点数|
|float128|f16|扩展精度浮点数|
|complex64,complex128,complex256|c8,c16,c32|分别用两个32位、64位或128位浮点数表示的复数|
|bool|?|存储True和False值的不二类型|
|object|O|Python对象类型|
|string_|S|固定长度的字符串类型，例如创建一个长度为10的字符串，应使用S10|
|unicode_|U|固定长度的Unicode类型，如U10|

## 一元ufunc
|函数|说明|
|:--------|:-------------|
|abs,fabs||
|sqrt||
|square||
|exp||
|log,log10,log2,log1p||
|sign||
|ceil||
|||