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
|函数|说明|
|:--------|:-------------|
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

## 基本数组的统计方法
|方法|说明|
|:--------|:-------------|
|sum|对数组全部元素或者轴向元素求和|
|mean|算数平均数|
|std,var|标准差和方差|
|min,max|最大值和最小值|
|argmin,argmax|最大值和最小值的索引|
|cumsum|所有元素的累计和|
|cumprod|所有元素的累计积|

## 数组的集合运算
|方法|说明|
|:------|:--------------|
|unique(x)|计算x中的唯一元素，并返回有序结果|
|intersect1d(x,y)|计算x和y中的公共元素，并返回有序结果|
|union1d(x,y)|计算x和y的并集，并返回有序结果|
|in1d(x,y)|得到一个表示x的元素是否包含于y的布尔型数组|
|setdiff1d(x,y)|集合的差，即元素在x中且不在y中|
|setxor1d(x,y)|集合的对称差，即存在于一个数组中但不存在于两个数组中|

## 常见的numpy.linalg函数
|函数|说明|
|:--------|:-------------|
|diag|以一维数组的方式返回方阵的对角线（或者非对角线）元素，或将一维数组转换为方阵（非对角线元素为0）|
|dot|矩阵乘法|
|trace|计算对角线元素的和|
|det|计算矩阵行列式|
|eig|计算方阵的本征值和本征向量|
|inv|计算方阵的逆|
|pinv|计算矩阵的Moore-Penrose伪逆|
|qr|计算QR分解|
|svd|计算奇异值分解|
|solve|解线性方程组Ax=b，其中A为一个方阵|
|lstsq|计算Ax=b的最小二乘解|

## 部分numpy.random函数
|函数|说明|
|:--------|:-------------|
|seed|确定随机数生成器的种子|
|permutation|返回一个序列的随机排列或返回一个随机排列的范围|
|shuffle|对一个序列就地随机排列|
|rand|产生均匀分布的样本值|
|randint|从给定的上下范围内随机选取整数|
|randn|产生正态分布的样本值|
|binomial|产生二项分布的样本值|
|normal|产生正态分布的样本值|
|beta|产生Beta分布的样本值|
|chisquare|产生卡方分布的样本值|
|gamma|产生gamma分布的样本值|
|uniform|产生在[0,1)中均匀分布的样本值|

# pandas
## 两种数据结构
|数据结构|说明|
|:--------|:-------------|
|Series|Series是一种类似于一维数组的对象，它有一组数据以及一组与之相关的数据标签（索引）组成（使用pd.Series()构造）|
|DataFrame|DataFrame是一种表格型的数据结构，它含有一组有序的列，每列可以是不同的值类型（使用pd.DataFrame()构造）|

## 导入导出数据
|函数|说明|
|:--------|:-------------|
|pd.read_csv(filename)|从CSV文件导入数据|
|pd.read_table(filename)|从限定分隔符的文本文件导入数据|
|pd.read_excel(filename)|从Excel文件导入数据|
|pd.read_sql(query, connection_object)|从SQL表/库导入数据|
|pd.read_json(json_string)|从JSON格式的字符串导入数据|
|pd.read_html(url)|解析URL、字符串或者HTML文件，抽取其中的tables表格|
|pd.read_clipboard()|从你的粘贴板获取内容，并传给read_table()|
|pd.DataFrame(dict)|从字典对象导入数据，Key是列名，Value是数据|
|df.to_csv(filename)|导出数据到CSV文件|
|df.to_excel(filename)|导出数据到Excel文件|
|df.to_sql(table_name, connection_object)|导出数据到SQL表|
|df.to_json(filename)|以Json格式导出数据到文本文件|

## df查看数据
### （此处df是DataFrame的缩写）
|方法|说明|
|:--------|:-------------|
|df.head(n)/ df.tail(n)|查看DataFrame的n行头部数据/尾部数据|
|df.shape()|查看行数和列数|
|df.info()|查看索引，数据类型和内存信息|
|df.index/df.columns|显示索引与列名|
|df.dtypes|显示各列的数据类型|
|df.describe()|查看数据的统计摘要|

## index的属性和方法
|方法|说明|
|:--------|:-------------|
|append|连接另一个index对象，产生一个新的index|
|diff|计算差集，并且得到一个index|
|intersection|计算交集|
|union|计算并集|
|isin|计算一个指示各值是否都包含在参数集合中的布尔型数组|
|delete|删除索引i处的元素，并得到新的index|
|drop|删除传入的值，并得到新的index|
|insert|将元素插入到索引i处，并得到新的index|
|is_monotonic|当各元素均大于等于前一个元素的时候，返回true|
|is_unique|当index没有重复值的时候。返回true|
|unique|计算index中唯一值的数组|

## df选取数据
### 可以按位置，列名，索引，切片选取数据，以下是较为常用的
|方法|说明|
|:--------|:-------------|
|df.loc[label]|label是选择的标签，可以返回series和DataFrame|
|df.iloc[num]|num是数字，可以是切片，可以返回series和DataFrame|
|df.at[label,label]|快速访问标量|
|df.iat[num,num]|快速访问标量|
|df.select_dtypes(include=['number','bool'],exclude=['unsignedinteger'])|按数据类型选择列|

## 数据操作
|方法|说明|
|:--------|:-------------|
|df.columns=[]|对所有列重命名|
|df.isnull()/df.notnull()|检查DataFrame对象中的空值、非空值，返回一个boolean数组|
|df.dropna(axis=0/1)|删除所有包含空值的行/列|
|df.fillna(i)|用i替换DataFrame的空值|
|s.astype(float)|将series中的数据类型更改为float类型|
|s.replace(a,b)|用b代替所有a的值|
|df.rename(columns={'old_name','new_name'})|选择性更改列名|
|df[df>n]|返回df中大于n的值|
|df.sort_values('column_name',ascending='True'/'False')|按照某列升序或降序排列数据|
|df.groupby('column_name')|按照某列进行分类,一般与计算函数连用，比如sum()|
|df.apply(np.sum,axis=0/1)|对每列或者每行进行sum(sum可以替换成别的函数或者操作)|
|df.append(df1)|将df1中的行添加到df的尾部|
|pd.concat([df,df1,df2,...],axis=0/1)|连接|
|df.join(df1)|连接|

## 统计
|函数|作用|
|:-----|:----|
|df.count()|统计非空值数量|
|df.sum()|汇总值|
|df.abs()|绝对值|
|df.mode()|众数|
|df.prod()|乘积|
|df.mean()|均值|
|df.corr()|相关系数|
|df.max()|最大值|
|df.min()|最小值|
|df.median()|中位数|
|df.std()|标准差|
|df.var()|无偏方差|
|df.sem()|平均值的标准误差|
|df.skew()|样本偏度|
|df.kurt()|样本峰度|
|df.quantile()|样本分位数|
|df.cumsum()|累加|
|df.cumprod()|累乘|
|df.cummax()|累积最大值|
|df.cummin()|累积最小值|

## 比较操作
|缩写|英文|中文|
|:-----|:-----|:----|
|eq|equal to|等于|
|ne|not equal to|不等于|
|lt|less than|小于|
|gt|greater than|大于|
|le|less than or equal to|小于等于|
|ge|greater than or equal to|大于等于|

## import matplotlib.pyplot as plt

### 一些常用的符号
|类型|常用的|符号|
|:----|:---|:---|
|linestyle：线形|直线|'-'|
||虚线|'--'|
||点线|':'|
||点划线|'-.'|
||星号|'*'|
|linestyle:散点形|点|'.'|
||方形|'s'|
||圆形|'o'|
||三角形|'^'|
|颜色|rgb表示方法/16进制/英文单词/首字母（注意b是blue，k是black）|


### 基础的函数
|函数|作用|
|:------|:-------|
|plt.vlines/hlines(x/y,ymin,ymax)|绘制水平线/垂直线|
|plt.plot(x,y,linestyle='',linewidth='',color='',alpha=''，label='')|结合第一个表，alpha是透明值，浮点数类型|
|plt.xlim/ylim(min,max)|设置x轴和y轴的范围|
|plt.xticks/yticks(list,text_list)|设置坐标轴的刻度，text_list是标签文本序列，可选|
|axis=ax.spines['left/right/bottom/top']|获取坐标轴|
|axis.set_position(('data',val))|设置坐标轴位置，比如val=0时就是将坐标轴的位置移动到0|
|axis.set_color()|设置坐标轴的颜色|
|plt.legend(loc='')|设置plot的label的显示位置，默认best，可以‘upper right’,'lower left','lower center','center left','center'等|
|plt.title("****)|设置图的标题|
|plt.xlabel("x")|设置x轴的名称|
|plt.ylabel("y")|设置y轴的名称|
|plt.grid(linestyle="")|设置网格线，参数可以不写|
|mp.tick_params(labelsize=8)|设置刻度字体大小|
|plt.annotate("备注内容", xycoords="data", xy=(x,y), textcoords='offset points', xytext=(x, y), fontsize=14, arrowprops=dict(arrowstyle='', connectionstyle=''))|添加注释，其中xycoords：参照类型 一般为'data' (以数据的值作为移动参照值)；textcoords：表示对于标注位置的描述（offset points表示参照点的偏移坐标系）；xytext：xy 偏差值，即标注位置是 xy 位置向右移动 30，向下移动30；fontsize：字体大小；arrowprops 是对图中箭头类型和箭头弧度的设置，需要用 dict 形式传入：其中arrowstyle='', #定义箭头样式；connectionstyle=''	#定义连接线的样式|
|plt.text(x,y,"内容", ha="",va="", size, alpha)|添加注释|
|plt.figure("窗口名", figsize=(4,3)，facecolor="")|新建窗口|


## 常用的图形实例
|图形|函数|说明|
|:-----|:-----|:---|
|线形图|plt.plot(x,y,'')|''里面可以是g--就是绿色的虚线|
|散点图|plt.scatter(x,y,s=100,c='')|s是size，c是color|
|饼状图|plt.pie(values, spaces, labels, colors, autopct='%d%%', shadow=True, startangle=90, radius=1)|spaces是扇形之间的间距列表，labels是标签列表，colors是颜色列表，autopct是标签所占比列格式，shadow是否显示阴影，startangle是逆时针绘制的起始角|
|柱状图|plt.bar(x, y, width, color="", label="", alpha=0.2)||
|直方图|plt.hist(data,bins,labels)|bins用来指定直方图的边界|
|等高线图|cntr = plt.contour(x, y, z, 8, colors='black', linewidths=0.5)|8表示绘制成8部分|