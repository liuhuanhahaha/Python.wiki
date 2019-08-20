### random module
1. randint（x,y）：随机取整函数，x,y均可取
2. randrange(x,y,z)：随机取数，x,y均可取，z为步长，可省略
3. choice（seq）：seq是列表，元组，字符串，返回随机项
4. shuffle（list）：随机打乱列表里的元素值，无返回值
5. random（）*x：返回0到x之间的随机浮点数,*x省略的话返回0到1之间的浮点数
6. uniform（x，y）：返回x到y之间一个随机的浮点数
7. sample（list，number）：在list中返回number个数量
### math module
1. ceil，floor（x）：返回x的向上，向下取整
2. modf（float num）：分别返回x的小数和整数部分
3. fmod（x，y）：返回x对y的余数
4. frexp（x）：返回（a，b），使得x=a*2**b
5. copysign(x,y)：将x变成与y相同的符号
### string 
1.字符串连接:使用+实现
2. 输出重复字符串：print("str" * 10)
3. str.split(ch,num)：切割字符串,返回一个列表，ch为切割字符，num为切割为几部分
4. str.find(ch, begin=0, end=len(string))：查找字符串中元素ch第一次出现的位置，返回左起第一个的下标，如没有返回-1，begin与end可以自己定义
5. rfind()：查找字符串元素第一次出现的位置，返回右起第一个的下表，如没有返回-1
6. str.index(str, beg=0, end=len(string))：查看元素下标，如没有
7. rindex()：从右侧查找索引
8. count()：查看元素在目标中的个数，可以写开始和结束的位置
9. replace()：替换,默认替换全部元素，可以指定替换个数，如果替换元素不存在，不做任何操作 print(name.replace("a", "w", 1))
10. capitalze()：把第一个字符大写
11. title()：把每一单词的首字母都大写
12. swapcase()：大小写转换
13. startswith()：判断目标是否以指定元素开头
14. endswith()：判断目标是否以指定元素结尾
15. lower()：目标全部以小写输出
16. upper()：目标全部以大写输出
17. isupper()：判断指定元素是不是大写
18. islower()：判断指定元素是不是小写
19. ljust()：左对齐，width为改变后的字符长度，不足的在右侧补空格，fall_char是改变补得是什么字符
20. rjust()：右对齐，width为改变后的字符长度，不足的在左侧补空格，fall_char是改变补得是什么字符
21. center()：居中，width为改变后的字符长度，不足的在两侧补空格，fall_char是改变补得是什么字符
22. zfill()：右对齐补0
23. strip():去除两端的空字符
24. partition():以传入内容分割三部分，和split（）类似，但是不会删除传入元素
25. isalpha（）:判断指定元素是不是都有字母组成
26. isdigit（）:判断指定元素是不是都有数字组成
27. isspace（）:判断指定目标是不是空格