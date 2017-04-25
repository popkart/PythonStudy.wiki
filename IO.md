# IO

### 文件读写
#### 打开文件
Python内置`open()`函数打开文件。

```
f = open('/home/xx/a.txt', 'r') #只读模式打开
content = f.read() #read()函数读取文件全部内容到内存中一个字符串
f.close() #用完必须关闭
```
Python引入了`with`语法来自动打开关闭资源

```
with open('/path/to/file', 'r') as f:
    f.read()  #读取全部到内存
    f.read(size) #每次最多读size字节
    f.readline() #每次读取一行
    f.readlines() #读取所有行，注意行包含最后的换行符\n，如要去掉需要strip
```
上述例子中的`f`这种对象被称为`file-like Object`。除了文件，还有内存字节流、网络流、自定义的流等，只要对象有`read()`方法就行。如可以用来临时缓冲的`StringIO`对象。

#### 打开二进制文件

```
>>> f=open('/Users/lz/Desktop/pp/aa/Scrapy-1.3.3/scrapy/core/__init__.py', 'rb') #二进制方式打开
>>> f.read() #返回的是字节数组,<class 'bytes'>
b'"""\nScrapy core library classes and functions.\n"""\n'
>>>f = open('/Users/michael/gbk.txt', 'r', encoding='gbk', errors='ignore') #使用gbk编码，并忽略解码遇到的error
```

#### 写文件
和读文件一样使用`open()`函数，只是获得文件句柄时传入参数不同，使用`w`或者`wb`。

```
f = open('/Users/michael/test.txt', 'w')
f.write('aloha!')
f.close()
```
同样可以用`with`关键字来打开文件。

### StringIO BytesIO

```
>>> from io import StringIO
>>> f = StringIO()
>>> f
<_io.StringIO object at 0x10b086948>
>>> f.write('alo')
3
>>> f.write('ha!')
3
>>> f.getvalue()
'aloha!'
>>>

# 用字符串初始化，并按需读取
>>> f = StringIO('Hello!\nHi!\nGoodbye!')
>>> for line in f.readlines():
...     print(line)
...
Hello!

Hi!

Goodbye!
```

同理，也有BytesIO，写入、读出都是`Bytes`类型。使用方法和StringIO类似。

### 文件操作和目录
操作文件和目录的函数一部分放在`os`模块中，一部分放在`os.path`模块中。

```
# 查看当前目录的绝对路径:
>>> os.path.abspath('.')
'/Users/michael'
# 首先把新目录的完整路径表示出来,join函数可以正确处理路径分隔符:
>>> os.path.join('/Users/michael', 'testdir')
'/Users/michael/testdir'
# 然后创建一个目录:
>>> os.mkdir('/Users/michael/testdir')
# 删掉一个目录:
>>> os.rmdir('/Users/michael/testdir')
#拆分路径，分为前部分和最后一个斜杠后部分，同样使用split而不是自己截字符串
>>> os.path.split('/Users/michael/testdir/file.txt')
('/Users/michael/testdir', 'file.txt')
#分割扩展名
>>> os.path.splitext('/path/to/file.txt')
('/path/to/file', '.txt')

# 对文件重命名:
>>> os.rename('test.txt', 'test.py')
# 删掉文件:
>>> os.remove('test.py')
```

复制文件竟然不在`os`模块！`shutil`模块提供了很多`os`模块的补充，如`copyfile()`函数。

```
#列出当前目录中所有子目录
>>> [x for x in os.listdir('.') if os.path.isdir(x)]
['.lein', '.local', '.m2', '.npm', '.ssh', '.Trash', '.vim', 'Applications', 'Desktop', ...]

#列出当前目录下所有py文件
>>> [x for x in os.listdir('.') if os.path.isfile(x) and os.path.splitext(x)[1]=='.py']
['apis.py', 'config.py', 'models.py', 'pymonitor.py', 'test_db.py', 'urls.py', 'wsgiapp.py']

```

### 序列化
#### 二进制序列化
Python提供了`pickle`模块来序列化。

```
>>>import pickle
>>>d = dict(name='Bob', age=20, score=88)
>>>pickle.dumps(d) #序列化对象到二进制Bytes
b'\x80\x03}q\x00(X\x04\x00\x00\x00nameq\x01X\x03\x00\x00\x00Bobq\x02X\x03\x00\x00\x00ageq\x03K\x14X\x05\x00\x00\x00scoreq\x04KXu.'

#序列化后直接写入文件，f为文件句柄
pickle.dump(d,f)

#反序列化
>>> d = pickle.loads(b'...')
>>> d = pickle.load(f) #同理直接读并反序列化

```
注意不同版本的Python可能序列化格式都不同。
#### JSON序列化
使用内置的`json`模块。

```
>>> import json
>>> #序列化
>>> d = dict(name='Bob', age=20, score=88)
>>> json.dumps(d)
'{"age": 20, "score": 88, "name": "Bob"}'

#反序列化
>>> json_str = '{"age": 20, "score": 88, "name": "Bob"}'
>>> json.loads(json_str) #也有json.load(f)来从文件中读取
{'age': 20, 'score': 88, 'name': 'Bob'}
```
JSON模块还可以序列化普通的类。其`dumps()`方法有其他[很多参数](https://docs.python.org/3/library/json.html#json.dumps)。

```
s = Student('Bob', 20, 88)

#定义一个转换函数，
def student2dict(std):
    return {
        'name': std.name,
        'age': std.age,
        'score': std.score
    }
#转换函数被调用
>>> print(json.dumps(s, default=student2dict))
{"age": 20, "name": "Bob", "score": 88}


```

把任意对象变成`dict`形式：通常class的实例都有一个`__dict__`属性，它就是一个`dict`。
`print(json.dumps(s, default=lambda obj: obj.__dict__))`
注意：定义了`__slots__`的class无法使用该功能。  
####反序列化

```
def dict2student(d):
    return Student(d['name'], d['age'], d['score'])

>>> json_str = '{"age": 20, "score": 88, "name": "Bob"}'
>>> print(json.loads(json_str, object_hook=dict2student))
<__main__.Student object at 0x10cd3c190>
```







