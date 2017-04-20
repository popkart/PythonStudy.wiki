# Python中的OOP

看代码：

```
class Student(object): #继承自object类，所有类都会继承的类，没合适的继承类就写这个

    def __init__(self, name, score): #第一个参数self是实例本身。有了这个方法，在创建实例的时候就不能传入空参数。
        self.name = name            #可以自由给实例绑定属性
        self.score = score

    def print_score(self):
        print('%s: %s' % (self.name, self.score))
        
#调用下，没有new关键词 
bart = Student('Bart Simpson', 59)
lisa = Student('Lisa Simpson', 87)
bart.print_score()
lisa.print_score()
        
```
类中定义的方法的第一个参数都是self，且不用我们传。其他方法可以当个函数用。Python允许对实例变量绑定任何属性。  

### 访问限制
* 在Python中，实例的**变量名**如果以`__`开头，就变成了一个私有变量（private），只有内部可以访问，外部不能访问.外部不能直接`bart.__name`来访问。
* 实例的变量名如果以`__`开头和**结尾**，叫做特殊变量。可以直接访问。
* `_`开头的变量约定是视为私有变量，但其实可以访问。
* 私有变量是Python对其进行了改名才无法访问的，比如`__name`被改成了`_Student__name`，用这个可直接访问。**不同版本的Python解释器可能会把`__name`改成不同的变量名**。

### 继承

```Python
class Animal(object):
    def run(self):
        print('Animal is running...')
        
class Dog(Animal):
    pass
```

子类存在父类的相同方法时，子类方法会覆盖父类方法，没啥差别。多态。

```
c = Dog() # c是Dog类型

>>> isinstance(c, Dog)
True
>>> isinstance(c, Animal) #多态
True
```

对于Python这样的动态语言来说，则不一定需要传入Animal类型。我们只需要保证传入的对象有一个`run()`方法就可以了：

```
class Timer(object):
    def run(self):
        print('Start...')
```

### 对象类型
* 使用`type`来判断对象类型，如：

```
>>> type(123)
<class 'int'>
>>> type('str')
<class 'str'>
>>> type(None)
<type(None) 'NoneType'>
>>> type(abs)
<class 'builtin_function_or_method'>
>>> type(a)
<class '__main__.Animal'>

```

* `type()`返回的是对应的`Class`类型(其实是`type`类型)。

```
>>> type(123)==type(456)
True
>>> type(123)==int
True
>>> type('abc')==type('123')
True
>>> type('abc')==str
True
>>> type('abc')==type(123)
False
>>> type(str)
<class 'type'>
```

* `types`模块内置了常量：

```
>>> import types
>>> def fn():
...     pass
...
>>> type(fn)==types.FunctionType
True
>>> type(abs)==types.BuiltinFunctionType
True
>>> type(lambda x: x)==types.LambdaType
True
>>> type((x for x in range(10)))==types.GeneratorType
True

```

* isinstance()判断对象的类型

```
>>> isinstance(b'a', bytes)
True
>>> isinstance('a', str)
True
>>> isinstance(h, Animal) #h是Animal类的实例
True

#判断一个变量是否是列出的类型中的一种
>>> isinstance([1, 2, 3], (list, tuple))
True
>>> isinstance((1, 2, 3), (list, tuple))
True

```

* `dir()`函数获得对象的所有属性和方法名的list。类`__xxx__`的属性和方法在Python中都是有特殊用途的，比如`__len__`方法返回长度。在Python中，如果你调用`len()`函数试图获取一个对象的长度，实际上，在`len()`函数内部，它自动去调用该对象的`__len__()`方法，如`len('abc')`等价于`'abc'.__len__()`。我们自己写类也可以有这些方法：

```
>>> class MyDog(object):
...     def __len__(self):
...         return 100
...
>>> dog = MyDog()
>>> len(dog)
```

配合`getattr()`、`setattr()`以及`hasattr()`，我们可以直接操作一个对象的状态，这些方法也是类似`len()`方法的实现原理，应该在`object`类中已实现:

```Python
>>> class MyObject(object):
...     def __init__(self):
...         self.x = 9
...     def power(self):
...         return self.x * self.x
...
>>> obj = MyObject()

#测试状态
>>> hasattr(obj, 'x') # 有属性'x'吗？
True
>>> obj.x
9
>>> hasattr(obj, 'y') # 有属性'y'吗？
False
>>> setattr(obj, 'y', 19) # 设置一个属性'y'
>>> hasattr(obj, 'y') # 有属性'y'吗？
True
>>> getattr(obj, 'y') # 获取属性'y'
19
>>> obj.y # 获取属性'y'
19
>>> getattr(obj, 'z', 404) # 获取属性'z'，如果不存在，返回默认值404
404

>>> getattr(obj, 'z') # 试图获取不存在的属性'z'，抛异常
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'MyObject' object has no attribute 'z'

#很灵活，可以获取函数，然后调用
>>> fn = getattr(obj, 'power') # 获取属性'power'并赋值到变量fn
>>> fn # fn指向obj.power
<bound method MyObject.power of <__main__.MyObject object at 0x10077a6a0>>
>>> fn() # 调用fn()与调用obj.power()是一样的
81
```

### 实例属性和类属性

Python是动态语言，可以动态给类创建的**实例**绑定属性。给实例绑定属性的方法是通过实例变量，或者通过`self`变量：

```
class Student(object):
    def __init__(self, name):
        self.name = name

s = Student('Bob')
s.score = 90
```
千万不要把实例属性和类属性使用相同的名字，因为**相同名称的实例属性将屏蔽掉类属性**，但是当你删除实例属性后，再使用相同的名称，访问到的将是类属性。

```
#类属性
class Student(object):
    name = 'Student'

>>> s = Student() # 创建实例s
>>> print(s.name) # 打印name属性，因为实例并没有name属性，所以会继续查找class的name属性
Student
>>> print(Student.name) # 打印类的name属性
Student
>>> s.name = 'Michael' # 给实例绑定name属性
>>> print(s.name) # 由于实例属性优先级比类属性高，因此，它会屏蔽掉类的name属性
Michael
>>> print(Student.name) # 但是类属性并未消失，用Student.name仍然可以访问
Student
>>> del s.name # 如果删除实例的name属性
>>> print(s.name) # 再次调用s.name，由于实例的name属性没有找到，类的name属性就显示出来了
Student

```



