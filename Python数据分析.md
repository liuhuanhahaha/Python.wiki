## numpy
### 数组创建函数
|函数|说明|
|-------:|-------------:|
|array|将输入数据（列表，元组，数组或者其他序列类型）转换为ndarray，要么显示指定dtype，要么推断出dtype。默认直接复制输入数据|
| asarray | 将输入转换为ndarray，如果输入时ndarray就不进行复制|
| arrange | 类似于内置的range，但返回的是一个ndarray，而不是列表 |
| ones、ones_like | 根据指定的形状创建一个全一数组，ones_like以另一个数组作为参数，并根据其形状和dtype创建一个全1数组|
| zeros、zeros_like | 与上行差不多，全0 |
| empty、empty_like | 创建新数组，但是只分配内存空间，但不填充任何值 |
| eye、identity | 创建一个正方的N*N单位矩阵（对角线为1，其余为0）|
