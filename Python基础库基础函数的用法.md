### random module

1. randint（x,y）：随机取整函数，x,y均可取

2. randrange(x,y,z)：随机取数，x,y均可取，z为步长，可省略

3. choice（seq）：seq是列表，元组，字符串，返回随机项

4. shuffle（list）：随机打乱列表里的元素值，无返回值

5. random（）*x：返回0到x之间的随机浮点数,*x省略的话返回0到1之间的浮点数

6. uniform（x，y）：返回x到y之间一个随机的浮点数

7. sample（list，number）：在list中返回number个数量

### math module

1.math.acos(x):弧度x的反余弦

2.math.acosh(x):弧度x的反正切

3.math.asin(x):弧度x的反正弦

4.math.asinh(x):弧度x的双曲正弦

5.math.atan(x):弧度x的反正切

6.math.atan2(y,x):弧度y/x的反正切

7.math.atanh(x):弧度x的反双曲正切

8.math.ceil(x):返回大于等于x的最小整数

9.math.copysign(x,y):将x的符号设置为y的符号

10.math.cos(x):弧度x余弦

11.math.cosh(x):弧度x的余弦值（角度）

12.math.degree(r):浮点数r从弧度转化为度数

13.math.e:常数e

14.math.exp(x):返回e的x次幂

15.math.fabs(x):返回浮点数的绝对值

16.math.factorial(x):返回x！

17.math.floor(x):返回小于等于x的最小整数

18.math.fmod(x,y):x除以y的模（比%产生更好的结果）

19.math.frexp(x):返回一个元组(m,e),其计算方式为：x分别除0.5和1,得到一个值的范围，
2**e的值在这个范围内，e取符合要求的最大整数值,然后x/(2**e),得到m的值
如果x等于0,则m和e的值都为0,m的绝对值的范围为(0.5,1)之间，不包括0.5和1

20.math.fsum(x):对迭代序列x中的值进行求和

21.math.hypoot(x,y):返回根号下x平方加上y的平方

22.math.isinf(x):如果x是正无穷大或负无穷大，则返回True,否则返回False

23.math.isnan(x):如果x不是数字True,否则返回False

24.math.ldexp(m,e):返回m*(2**e)的值

25.math.log(x,b):返回x的自然对数，默认以e为基数，base参数给定时，将x的对数返回给定的base,计算式为：log(x)/log(base)

26.math.log1p(x):返回x+1的自然对数(基数为e)的值

27.math.modf(x):返回由x的小数部分和整数部分组成的元组

28.math.pi:常数π

29.math.pow(x,y):返回x的y次幂

30.math.radians(d):将d从角度转换为弧度值

31.math.sqrt(x):返回x的平方根

32.math.trync(x):返回x的整数部分   

### string

1. 字符串连接:使用+实现

2. 输出重复字符串：print("str" * 10)

3. str.split(ch,num)：切割字符串,返回一个列表，ch为切割字符，num为切割为几部分

4. str.find(ch, begin=0, end=len(string))：查找字符串中元素ch第一次出现的位置，返回左起第一个的下标，如没有返回-1，begin与end可以自己定义

5. rfind()：查找字符串元素第一次出现的位置，返回右起第一个的下表，如没有返回-1

6. str.index(str, beg=0, end=len(string))：查看元素下标，如没有


7. rindex()：从右侧查找索引

8. str.count(ch, start= 0,end=len(string))：查看元素ch在str中的个数

9. str.replace(old, new[, max])：Python replace() 方法把字符串中的 old（旧字符串） 替换成 new(新字符串)，如果指定第三个参数max，则替换不超过 max 次。

10. str.capitalze():返回字符串副本，首字母大写

11. str.title()：把每一单词的首字母都大写

12. str.swapcase()：将str中的大写字母变成小写，小写字母变成大写

13. str.startswith(x,start,end)：str是以x开头则返回True

14. str.endswith(x,start,end)：str是以x结尾则返回True

15. str.lower():将str中的字符全部转化为小写

16. str.upper()：将str中的字符全部转化为大写

17. str.isupper()：所有可大写的字符全是大写则返回True

18. str.islower()：所有可小写的字符全是小写则返回True

19. str.ljust(width,"ch")：左对齐，返回长度为width的字符串，ch为补齐字符

20. str.rjust(width,"ch")：右对齐，返回长度为width的字符串，ch为补齐字符

21. str.center(width,"ch")：居中，返回长度为width的字符串，ch为补齐字符

22. str.zfill(w)：返回str的副本，如果比w短，就在开始处添加0使其长度为w

23. str.strip(chars)：将开始处和结尾处的空白字符进行删除（lstrip:仅删除开始处空白，rstrip：仅删除结尾处的空白）

24. str.partition(ch)：返回包含三个字符串的元组（str在ch的最左边之前的部分，ch,str在ch之后的部分，如果ch不在str中则返回s和两个空字符串）

25. str.isalpha（）:若str均为字母构成则返回True

26. str.isdigit（）:若str均为字母构成则返回True

27. str.isspace（）:若str非空且均为空格构成则返回True

28. str.printable()：如果str非空，其中每个字符都是可打印的，不包括换行，就返回true
