
### Pipe & IO
有五个操作符

| OP | NAME | DESCRIPTION |
| ------ | ------ | --- |
| **&verbar;**| PIPE | 跟shell中的管道用法一样，只不过这里传递带数据结构的数据， x &verbar; f => f(x) |
| \$  |LEFT_PIPE | f &verbar; x => f(x)； 注："\$"优先级比"&verbar;"高，右结合，一个参数的函数可以不用写括号 |
|-> |PIPE_ASSIGN | 可以把运行中的结果保存到一个变量中去，v -> "t"  |
| &>  | WRITE  | 写数据到文件； v &> "out"  |
| &>> | APPEND | 追加数据到文件；v &>> "out" |
| \$> | BIN_WRITE | 二进制输出   |

IO重定向到文件：`&>, &>>`， 可迭代对象会自动按行保存，非str，会被转为json格式 （处理文本）; 有一些其他函数可以对数据的格式化，常用函数：`format, listFormat, tojson, dumps`等

通过管道把不同函数组合起来

```python
# 从每行都是一个json字符串的文件中解析出json，并选择["color","size"]两个字段，重新写入新的文件
cat$"josn.log" | tojson |  colSel@["color","size"] &> "new_json.log"
 # 统计目录下所有py源文件中的函数定义的数量
cat$"source/*" | egrep@ "^def\s" | wc 
 # 输出目录下所有py源文件中的函数名称
cat$"source/*" | egrep@ "^def\s" | extract@ "def\((\w+)\)" |
                                     format@"{0}" | list
 
 
# NLP中的一个常见任务，把分词文件映射成one-hot形式
# 输入文件格式，空格分开的句子 "knowledge is power"  =>  输出是"100 2 3"这种格式
# 并且要统计词频，只取top 10000的高频词，不在高频词中的当作UNK，映射到2
word_count = cat$ "input.txt" | split@" " | flatMap @ slf | mapValues@ len | list 
sorted(word_count, key=L(x):x[1], reverse = True)
# word: index file;  maping start from 10
word_count | colSel@0 | zipWithIndex(_, 10) | format@ "{0}\t{1}" &> "words"
# 只使用top10000高频词
word_idx_dict = cat$"words" | take@10000 | split@"\t" | dict
#  不在10000个词中的词用2代替，
cat("input.txt") | split@" " | mmap@int | 
            mmap@ word_idx_dict.get(_, 2)  | listFormat@"{0}"  &>  "output.txt"
```
