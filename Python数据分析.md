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
|abs,fabs|计算整数，浮点数或复数的绝对值，对于复数绝对值，可以使用更快的fabs|
|sqrt|计算各元素的平方根|
|square|计算各元素的平方|
|exp|计算各元素的指数e的x方|
|log,log10,log2,log1p|分别为底数为e，底数为10，底数为2的log，log(1+x)|
|sign|计算各元素的正负号：1,0，-1|
|ceil|计算各元素的ceiling值，即大于等于该值的最小整数|
|floor|计算各元素的floor值，即小于等于改制的最大整数|
|rint|将各元素的值四舍五入到最接近的整数，保留dtype|
|modf|将数组的小数和整数部分以两个独立数组的形式返回|
|isnan|返回一个表示哪些值是NaN的布尔型数组|
|isfinite,isinf|分别返回一个表示哪些元素是有穷的，或者哪些元素是无穷的的布尔型数组|
|cos,cosh,sin,sinh,tan,tanh|三角函数|
|arccos,arccosh,arcsin,arcsinh,arctan,arctanh|反三角函数|
|logical_not|计算各元素not x的真值，相当于-arr|

##  二元ufunc
|add|将数组中对应的元素相加|
|subtract|从第一个数组中减去第二个数组中的元素|
|multiply|数组元素相乘|
|divide,floor_divide|出发或向下圆整除法（丢弃余数）|
|power|对第一个数组中的元素A，根据第二个数组中的相应元素B,计算A的B次方|
|maximum,fmax|元素级最大值的计算，fmax将忽略NaN|
|minimum,fmin|与上相反|
|mod|元素级的求模计算|
|copysign|将第二个数组中的值的符号复制给第一个数组中的值|
|greater,greater_equal,equal,not_equal,less,less_equal|执行元素级的比较运算、最终产生布尔型数组|
|logical_and,logical_or,logical_xor|元素级的真值逻辑运算，与或非|
