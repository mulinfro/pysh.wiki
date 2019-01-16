
python有与系统交互的接口，但是使用起来很麻烦；另一方面大家熟悉的shell很方便与系统交互，但其本身语法很弱，一些复杂些的需求往往需要写其它脚本(比如python脚本)。pysh提供了很方便调用shell命令的接口，目的是**联接python和shell的各自优点**，方便在命令行交互式下使用！

### 调用shell命令
* "\$"后面直接接bash命令; 
* sh关键字后面接bash命令的字符串，来调用命令;   传递不同的命令字符串，可以执行不同任务
* osCall是调用bash命令的函数，与sh关键字不同的是osCall有返回值

```python
$ ls | grep py
$ vim "test.psh"
```
 sh 关键字
```python
cmd = " rm %s"
files = ls(".", 'rf') | grep@".tmp"
for( f in files)
    sh cmd % f   # 删除目录,子目录下所有tmp文件
end
```

cd 关键字
```python
# sh "cd /home/user/"不会生效， 因为是调用子进程运行shell命令， cd在当前进程不会生效

cd "/home/user/" + "docs"
CDHIST   # 全局变量，记录最近访问的目录列表
cd 1  # cd 1 == cd CDHIST[1][1]

r = osCall("python3 run.py") 
if(r.returncode != 0)      
    print("Error in: run.py")  
end
```
注：**想要在当前进程改变工作目录，需要使用cd关键字**

### python函数重实现的shell命令
上面的使用方式返回值只是文本，如果这些命令能返回带数据结构的结果，就能很方便的组合命令，做不同的处理，做一些复杂的操作，由此pysh提供了一些**常用shell命令的同名函数**。

shell命令为了实现各种变化，定义了很多可选参数，这些难以记忆。函数化shell命令的好处就是，能大大简化每个命令的可选参数。每个函数只需处理好自己的逻辑即可，可选功能可以让其他函数处理。为此，重写的命令只实现了原shell命令的主要功能，再搭配上少量的常用可选参数; 尽量将用法简单化

```python
cat("/home/user/doc/*")  # lazy values 
ls("/home/user/", "f")   # "f" is optional, will return only files

files = ls(".", "fr") | egrep@"\.psh$" | list    # 当前目录下psh文件，包含子目录
n = cat(files) | egrep@"^def " | wc              # 计算所有psh文件中的函数数量
```
