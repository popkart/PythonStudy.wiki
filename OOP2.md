# Python OOP 2
当我们定义了一个class，创建了一个class的实例后，我们可以给该实例绑定任何属性和方法。  
给class绑定方法：

```
>>> def set_score(self, score):
...     self.score = score
...
>>> Student.set_score = set_score

#所有实例都可以调用
>>> s.set_score(100)
>>> s.score
100
>>> s2.set_score(99)
>>> s2.score
99


#单独给实例绑定方法，只有该实例可用
>>> def set_age(self, age): # 定义一个函数作为实例方法
...     self.age = age
...
>>> from types import MethodType
>>> s.set_age = MethodType(set_age, s) # 给实例绑定一个方法
>>> s.set_age(25) # 调用实例方法
>>> s.age # 测试结果
25

```

### __slots__

Python允许在定义class的时候，定义一个特殊的`__slots__`变量，来限制该class实例能动态增加的属性：


```
class Student(object):
    __slots__ = ('name', 'age') # 用tuple定义允许绑定的属性名称

>>> s = Student() # 创建新的实例
>>> s.name = 'Michael' # 绑定属性'name'
>>> s.age = 25 # 绑定属性'age'
>>> s.score = 99 # 绑定属性'score',没有在__slots__里，所以报错
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Student' object has no attribute 'score'
```

使用`__slots__`要注意，`__slots__`定义的属性仅对当前类实例起作用，对继承的子类是不起作用的。	除非在子类中也定义`__slots__`，这样，子类实例允许定义的属性就是自身的`__slots__`加上父类的`__slots__`。

### @property
Python内置的`@property`**装饰器**就是负责把一个方法变成属性调用的：

```
class Student(object):

    @property
    def score(self):
        return self._score

    @score.setter
    def score(self, value):
        if not isinstance(value, int):
            raise ValueError('score must be an integer!')
        if value < 0 or value > 100:
            raise ValueError('score must between 0 ~ 100!')
        self._score = value
       
       
#怎么使用？
>>> s = Student()
>>> s.score = 60 # OK，实际转化为s.set_score(60)
>>> s.score # OK，实际转化为s.get_score()
60
>>> s.score = 9999
Traceback (most recent call last):
  ...
ValueError: score must between 0 ~ 100!
```

注意到这个神奇的`@property`，我们在对实例属性操作的时候，就知道该属性很可能不是直接暴露的，而是通过`getter`和`setter方法来实现的。

还可以定义只读属性，只定义getter方法，不定义setter方法就是一个只读属性。

### 多重继承
Python支持多重继承，也就是所谓`MixIn`混入。


```
class Dog(Mammal, RunnableMixIn, CarnivorousMixIn):
    pass
```

Python中形如`__xxx__`的变量或者函数都是有特殊用途的。如`__str__()`函数类似于Java中的`toString()`方法。定义下面两个函数：

```
    def __str__(self):     #print的时候会被调用
        return 'Student object (name=%s)' % self.name
    __repr__ = __str__     # repr是给开发者用的，在Python的交互模式中输入变量后回车显示的是它的内容

```

如果一个类想被用于`for ... in`循环，类似list或tuple那样，就必须实现一个`__iter__()`方法，该方法返回一个`迭代对象`，然后，Python的for循环就会不断调用该迭代对象的`__next__()`方法拿到循环的下一个值，直到遇到`StopIteration`错误时退出循环。

```
class Fib(object):
    def __init__(self):
        self.a, self.b = 0, 1 # 初始化两个计数器a，b

    def __iter__(self):
        return self # 实例本身就是迭代对象，故返回自己

    def __next__(self):
        self.a, self.b = self.b, self.a + self.b # 计算下一个值
        if self.a > 100000: # 退出循环的条件
            raise StopIteration()
        return self.a # 返回下一个值
```

如果要实现list的`[]`操作符来取元素，需要实现`_getitem_()`方法。从这里可以看出，Python不用强制类继承某个接口，就可以让类的表现与list、tuple没什么区别。

```
class Fib(object):
    def __getitem__(self, n):
        a, b = 1, 1
        for x in range(n):
            a, b = b, a + b
        return a
```

list还有切片方法如`list(range(10)[1:5]`，要判断传入的参数是否是slice类型。

```
class Fib(object):
    def __getitem__(self, n):
        if isinstance(n, int): # n是索引
            a, b = 1, 1
            for x in range(n):
                a, b = b, a + b
            return a
        if isinstance(n, slice): # n是切片
            start = n.start
            stop = n.stop
            if start is None:
                start = 0
            a, b = 1, 1
            L = []
            for x in range(stop):
                if x >= start:
                    L.append(a)
                a, b = b, a + b
            return L
        
```

这个还不完善，没有对传入的参数为负和步长进行处理。



当调用不存在的属性时，比如`score`，Python解释器会试图调用`__getattr__(self, 'score')`来尝试获得属性，这样，我们就有机会返回score的值。也可以返回函数，以`age()`为例：

```
class Student(object):

    def __getattr__(self, attr):
       if attr=='score':
             return 99
       if attr=='age':
            return lambda: 25
#调用方式： s.age() 和 s.score
```

这样我们就实现了类的属性和方法的完全动态调用。注意只有在调用**没有的函数或属性**的时候才会调用`__getattr__(self, 'score')`方法。如果调用一个没有的属性，在未写这个方法时，会抛异常；写了之后，默认返回是None。为了保持一致，可以在该方法最后加上(如果都没命中就抛)：`raise AttributeError('\'Student\' object has no attribute \'%s\'' % attr)
`。

`__call__()`方法在调用实例本身的时候被调用。它还可以包含参数。如：

```
class Student(object):
    def __init__(self, name):
        self.name = name

    def __call__(self):
        print('My name is %s.' % self.name)
 
#调用方式
>>> s = Student('Michael')
>>> s() # self参数不要传入
My name is Michael.

```

能被调用的对象都是`callable`对象，如函数或包含`__call__()`方法的对象：

```
>>> callable(Student())
True
>>> callable(max)
True
>>> callable([1, 2, 3])
False
>>> callable(None)
False
>>> callable('str')
False
```

### 枚举
通过枚举类来实现。

```
>>> from enum import Enum
>>>
>>> Month = Enum('Month', ('Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'))
>>> for name, member in Month.__members__.items():
...     print(name, '=>', member, ',', member.value)
...
Jan => Month.Jan , 1
Feb => Month.Feb , 2
Mar => Month.Mar , 3
Apr => Month.Apr , 4
May => Month.May , 5
Jun => Month.Jun , 6
Jul => Month.Jul , 7
Aug => Month.Aug , 8
Sep => Month.Sep , 9
Oct => Month.Oct , 10
Nov => Month.Nov , 11
Dec => Month.Dec , 12
>>>
```

访问枚举有很多方法：

```
>>> day1 = Weekday.Mon
>>> print(day1)
Weekday.Mon
>>> print(Weekday.Tue)
Weekday.Tue
>>> print(Weekday['Tue'])
Weekday.Tue
>>> print(Weekday.Tue.value)
2
>>> print(day1 == Weekday.Mon)
True
>>> print(day1 == Weekday.Tue)
False
>>> print(Weekday(1))
Weekday.Mon
>>> print(day1 == Weekday(1))
True
>>> Weekday(7)
Traceback (most recent call last):
  ...
ValueError: 7 is not a valid Weekday
```

### metaclass

`type()`函数可以查看一个类型或变量的类型，又可以创建出新的类型，比如，我们可以通过`type()`函数创建出Hello类，而无需通过`class Hello(object)...`的定义：

```
>>> def fn(self, name='world'): # 先定义函数
...     print('Hello, %s.' % name)
...
>>> Hello = type('Hello', (object,), dict(hello=fn)) # 创建Hello class
>>> h = Hello()
>>> h.hello()
Hello, world.
>>> print(type(Hello))
<class 'type'>
>>> print(type(h))
<class '__main__.Hello'>

```

要创建一个class对象，type()函数依次传入3个参数：

1. class的名称；
1. 继承的父类集合，注意Python支持多重继承，如果只有一个父类，别忘了tuple的单元素写法；
1. class的方法名称与函数绑定，这里我们把函数fn绑定到方法名hello上。
**通过type()函数创建的类和直接写class是完全一样的**，因为Python解释器遇到class定义时，仅仅是扫描一下class定义的语法，然后调用`type()`函数创建出class。

正常情况下，我们都用`class Xxx...`来定义类，但是，`type()`函数也允许我们动态创建出类来，也就是说，动态语言本身支持运行期动态创建类，这和静态语言有非常大的不同，要在静态语言运行期创建类，必须构造源代码字符串再调用编译器，或者借助一些工具生成字节码实现，本质上都是动态编译，会非常复杂。  

除了使用`type()`动态创建类以外，要控制类的创建行为，还可以使用`metaclass`。
先定义metaclass，就可以创建类，最后创建实例。
所以，metaclass允许你创建类或者修改类。换句话说，你可以把类看成是metaclass创建出来的“实例”。  
通常我们用不到这个技能。但操作数据库的ORM比较适宜用这个。
[廖雪峰的网站，metaclass](http://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/0014319106919344c4ef8b1e04c48778bb45796e0335839000)

