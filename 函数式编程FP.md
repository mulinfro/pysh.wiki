
函数式编程方便函数复用，能写出高效简洁的代码，非常适合数据处理！ 函数式编程有很多特性，pysh主要用到了**匿名函数 偏函数 高阶函数 模式匹配**等特性， 搭配上管道，很方便。然而，**数据不可变**这一原则pysh并没有强调，也不保证。

### 匿名函数/偏函数/柯里化
匿名函数在前面基础语法章节有介绍。

偏函数：固定函数的某一个或几个参数，返回一个新的函数，方便构造新函数和函数的调用,复用

```python
# 匿名函数 L == lambda
a = L(x, y): x + y  
L(x, y, z): {t = x*2, t > y and t < z}   # block expr, last expr value as output
​
# 用"_"占位符表示暂时未知的参数
# 一个 二元表达式 中只能有一个未知参数 "_"
_ > 2 ** 3  # L(x): x>2**3
len(_) > 2  # L(x): len(x) > 2
# 函数可以有多个 _
foo = L(a,b,c): a + b+c
foo(x, _, _)    # L(y,z): foo(x, y, z)
dmap(_[0], _[1].strip(), _)
​
# 函数柯里化
# @, 函数固定最左边的参数，返回一个参数，好处是不用写括号
b = foo@1     #  b(2,3) == 1+2+3
map@len # 给定list求每个元素的长度
​
# nnn文件中的词汇表，去除了这些,.!"符号
cat("nnn.txt") | map( _.split(), _) | 
               flatMap@ _.strip(',.!"')  | uniq
```

注：不支持 **obj[ _ ]** 的偏函数

高阶函数
常用高阶函数有`map, filter, flat, flatMap, join, foldl` 等；除此之外pysh定义了更多的高阶函数，这些函数主要来源实际应用中遇到的需求，方便数据处理使用。

具体有哪些函数可以参看章节：内建函数库

举个例子：dirsMap
```
目录结构：
folder1 -- files1_1， files1_2, ...
folder2 -- files2_3， files2_5, ...
...
现在需要对所有文件夹下的文件分别做一个操作: search_key
​
如下即可：
dirsMap(search_key, ls(".", "d" ))
```

### 模式匹配
模式匹配适合做数据的展开，能清晰的描述一些用if else会很罗嗦的情况

# 模式匹配语法      match_pattern => expr or block_expr
```python
case data_match(x,y)
    # 值匹配, 匹配Num, String, Bool, None等
    "hello", True => ”matched values"
    # x匹配Int类型; _ 表示y可以匹配anything
    a:Int, _ => "a == 99, y == anything"
    # []匹配可变长度的list/tuple;  空[]匹配空[]; 
    # ()匹配固定长度的list/tuple 
    # [a,b,c] 匹配 [1,2,3,4,5] => a=1,b=2,c=[3,4,5] 
    [ax,bx,[]], (ay,by)  => {"len(x) == 2, len(y) == 2", (ax+ay, bx + by) } 
    # 可以嵌套， xs = x[2:], c=y[1][1]
    [1,[2,3],xs],("food", ("music", c)) => "x==[1,[2,3],...], y==("food", ("music", anything))"  
    # 条件语句匹配   
    if x+y>100 => {"conditional statement match", x+y }
    # 万能匹配； 放在最后面
    otherwise => {print("not matched"), None}
end

# 模式匹配匿名函数
# 两个关键词 caselambda or CL
case x: { xa:int => print(xa), xs:str => 0, _ => -1}
case x,y: { if x > y => x, otherwise => y}
​```

一个例子：将列表的奇数项和偶数项相加，如果最后一项是奇数列则保存

```python
lst = [1:99]
​
# 递归的写法；由于没有尾递归优化，会栈溢出 
case odd_even_add(lst)     
    if type(lst) != list => []
    []  => []
    (o) => [o]
    [o,e,s] => [o+e] + odd_even_add(s)
end
​
# 迭代
case odd_even_add(lst)
    if type(lst) != list => []
    []  => []
    (o) => (o, [])
    [o,e,s] => (o+e,s)
end
​
ans = []
while(lst)
   t = odd_even_add(lst)
   break if not t
   ans.append(t[0])
   lst = t[1]
end
```