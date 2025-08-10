# Python笔记

# 语法

## 内置容器类型

### 字符串

- 索引
    - 正向索引：0, 1, …, len(str) - 1
    - 逆向索引：-len(str), …, -2, -1
    - 用str[index]取得索引处的字符（python中不区分字符和字符串，字符是长度为1的str），当index不在上述范围中时会抛出IndexError
- 切片
    - 完整形式：str[start: end: step]，切片结果不含end处字符
    - 当start省略时，start = 0 if step > 0 else -1
    - 当end省略时，end = len(str) if step > 0 else -len(str) - 1
    - 当step省略时，step = 1，第二个 ’:’ 也可以省略
    - start和end支持正负索引混合使用，但是step为0会报错，当step>0而end≤start或step<0而end≥start结果为空。start和end超出索引范围不会报错，而是截断到有效范围
    - 关于切片赋值，请参考列表的切片（字符串为不可改变类型）
- 转义字符（在字符串中，即被单引号或双引号包裹）
    
    
    | \（在行尾） | 续行符 |
    | --- | --- |
    | \\ | 一个反斜杠 |
    | \’ | 单引号 |
    | \” | 双引号 |
    | \b | 退格 |
    | \000 | 空 |
    | \n | 换行符 |
    | \r | 回车，移动至开头 |
    | \t | 横向制表符 |
- 操作符
    
    
    | + | 字符串连接 |
    | --- | --- |
    | * | 重复输出字符串 |
    | in | 成员运算符 - 如果字符串中包含给定的字符返回 True |
    | not in | 成员运算符 - 如果字符串中不包含给定的字符返回 True |
    | % | 格式字符串 |
- 格式化
    
    
    | %c | 格式化字符及其ASCII码 |
    | --- | --- |
    | %s | 格式化字符串 |
    | %d | 格式化整数 |
    | %u | 格式化无符号整型 |
    | %o | 格式化无符号八进制数 |
    | %x | 格式化无符号十六进制数 |
    | %X | 格式化无符号十六进制数（大写） |
    | %f | 格式化浮点数字，可指定小数点后的精度 |
    | %e | 用科学计数法格式化浮点数 |
    | %E | 作用同%e，用科学计数法格式化浮点数 |
    | %g | %f和%e的简写 |
    | %G | %f 和 %E 的简写 |
    | %p | 用十六进制数格式化变量的地址 |
    
    最常用：%d，%f，%s
    
    ```python
    num1 = 10
    num2 = 1.5
    # %oxd, %.xf的x分别表示整数的位数和浮点数的小数位数
    print('num : %03d, %.2f' % (num1, num2))
    # 当涉及多个格式化操作符，需要用括号括起来
    
    ```
    
- 三引号
    
    三引号（一侧有三个单引号或三个双引号）括起来的字符串可以跨多行，跨越多行时的\n也会被打印
    
- 其他格式化方法
    - .format
        
        ```python
        num1 = 10
        num2 = 1.5
        print('{0}, {1}'.format(num1, num2))
        print('{}, {}'.format(num1, num2))
        ```
        
    - f_string
        
        ```python
        num1 = 10
        num2 = 1.5
        print(f'{num1}, {num2}')
        ```
        
    
    上述两种方法若要输出花括号，要用两层花括号代替。执行时会从外向内每两层结合，若剩余一层则进行格式化
    
- 成员函数
    - count(str, begin = 0, end = len(string))
    - find(str, begin = 0, end = len(string)),rfind(…)
    - index(str, begin = 0, end = len(string)),rindex(…)
        
        与find的区别是：find找不到会报错，index不会
        
    - isalnum()
        
        如果至少有一个字符且全部字符都是字母或数字则返回True，否则False
        
    - isalpha()
    - isdigit()
    - isnumeric()
        
        与isdigit()的区别是：isdigit只认1~9的数字，isnumeric()认中文数字及计数单位、罗马数字、分数字符等
        
    - islower()
    - isupper()
    - upper()
    - lower()
    - isspace()
    - strip(s)
        
        返回移除了开头和结尾的字符串s的字符串，若不传入参数，则移除所有空字符
        
    - split(s)
        
        返回列表，元素为s分割字符串所得子串，若不传入参数，则按任意空字符拆分
        

### 列表

| 1 | [list.append(obj)](https://www.runoob.com/python3/python3-att-list-append.html)在列表末尾添加新的对象 |
| --- | --- |
| 2 | [list.count(obj)](https://www.runoob.com/python3/python3-att-list-count.html)统计某个元素在列表中出现的次数 |
| 3 | [list.extend(seq)](https://www.runoob.com/python3/python3-att-list-extend.html)在列表末尾一次性追加另一个序列中的多个值（用新列表扩展原来的列表） |
| 4 | [list.index(obj)](https://www.runoob.com/python3/python3-att-list-index.html)从列表中找出某个值第一个匹配项的索引位置 |
| 5 | [list.insert(index, obj)](https://www.runoob.com/python3/python3-att-list-insert.html)将对象插入列表 |
| 6 | [list.pop([index=-1])](https://www.runoob.com/python3/python3-att-list-pop.html)移除列表中的一个元素（默认最后一个元素），并且返回该元素的值 |
| 7 | [list.remove(obj)](https://www.runoob.com/python3/python3-att-list-remove.html)移除列表中某个值的第一个匹配项 |
| 8 | [list.reverse()](https://www.runoob.com/python3/python3-att-list-reverse.html)反向列表中元素 |
| 9 | [list.sort( key=None, reverse=False)](https://www.runoob.com/python3/python3-att-list-sort.html)对原列表进行排序 |
| 10 | [list.clear()](https://www.runoob.com/python3/python3-att-list-clear.html)清空列表 |
| 11 | [list.copy()](https://www.runoob.com/python3/python3-att-list-copy.html)复制列表 |

注意：

- python的GC机制与C++不同，lst[::]不是一个临时对象，而是创建一个浅拷贝，只是之后引用计数归零后才会销毁。所以以下操作不会修改原列表：
    
    ```python
    lst1 = list(range(5)) # lst1 = [0, 1, 2, 3, 4]
    lst2 = lst1[1:3] # lst2 = [1, 2]
    lst2.append(3) # lst2 = [1, 2, 3], lst1 = [0, 1, 2, 3, 4]
    # 注意，这里列表的元素int为不可修改，如果是可修改，会因为浅拷贝影响lst1
    ```
    
- 而通过切片赋值逻辑和以上不同，虽然调用的语法相似，但是实际调用的是不同的成员函数，直接修改了原列表
    
    ```python
    lst1 = list(range(5)) # lst1 = [0, 1, 2, 3, 4]
    lst1[0:2] = [5, 6] # lst1 = [5, 6, 2, 3, 4]
    ```
    
- 切片赋值时，仅当step = 1（默认为1）时，可以不要求赋值列表的元素个数和被赋值切片的元素个数相等
- 如果自定义的类想要定义索引和切片操作
    - 定义成员函数__getitem__(self, index)和__setitem__(self, index, value)
    - 上述函数内部调用isinstance(<实例>,<类>)函数进行if判断，判断是索引还是切片
    - 如果判断是切片，通过start, stop, step = index.indices(len(self.data))获取切片的三个值（slice.indices(<序列长度>返回start,stop,step元组，会填充默认值、将负数索引转化为正数索引、进行边界检查确保start和stop在范围内）
    - 若为__getitem__，返回构造函数的调用；若为__setitem__，通过iter(value)检验可迭代性然后赋值……

### 元组

与列表相比，不同之处在于不能修改元素的值

单个元素创建元组的时候需要加逗号（可以不用括号），只有括号会被认为是运算符

### 字典

- 创建
    
    ```python
    # 直接用花括号
    dt1 = {1:'a', 2:'b'}
    
    # 使用dict的构造函数，但是键的类型有限制
    dt2 = dict(a = 1, b = 2)
    # dt2为{'a': 1, 'b': 2}
    
    # 传入长度为2序列构成的可迭代对象
    data = [('name', 'Bob'), ('age', 20)]
    dt3 = dict(data)
    
    # 复制字典
    dt4 = dict(dt3)
    
    # 字典推导式
    dt5 = {x: x**2 for x in range(5)}
    
    # zip
    keys = ["name", "age", "city"]
    values = ["Alice", 25, "Beijing"]
    dt6 = dict(zip(keys, values))
    # zip函数用于将多个可迭代对象（如列表、元组、字符串等）中对应位置的元素 “打包” 成一个个元组，返回一个迭代器（zip 对象）
    ```
    

| 1 | [dict.clear()](https://www.runoob.com/python3/python3-att-dictionary-clear.html)删除字典内所有元素 |
| --- | --- |
| 2 | [dict.copy()](https://www.runoob.com/python3/python3-att-dictionary-copy.html)返回一个字典的浅复制 |
| 3 | [dict.fromkeys(seq, val](https://www.runoob.com/python3/python3-att-dictionary-fromkeys.html))创建一个新字典，以序列seq中元素做字典的键，val为字典所有键对应的初始值 |
| 4 | [dict.get(key, default=None)](https://www.runoob.com/python3/python3-att-dictionary-get.html)返回指定键的值，如果键不在字典中返回 default 设置的默认值 |
| 5 | [key in dict](https://www.runoob.com/python3/python3-att-dictionary-in.html)如果键在字典dict里返回true，否则返回false |
| 6 | [dict.items()](https://www.runoob.com/python3/python3-att-dictionary-items.html)以列表返回一个视图对象 |
| 7 | [dict.keys()](https://www.runoob.com/python3/python3-att-dictionary-keys.html)返回一个视图对象 |
| 8 | [dict.setdefault(key, default=None)](https://www.runoob.com/python3/python3-att-dictionary-setdefault.html)和get()类似, 但如果键不存在于字典中，将会添加键并将值设为default |
| 9 | [dict.update(dict2)](https://www.runoob.com/python3/python3-att-dictionary-update.html)把字典dict2的键/值对更新到dict里 |
| 10 | [dict.values()](https://www.runoob.com/python3/python3-att-dictionary-values.html)返回一个视图对象 |
| 11 | [dict.pop(key[,default])](https://www.runoob.com/python3/python3-att-dictionary-pop.html)删除字典 key（键）所对应的值，返回被删除的值。 |
| 12 | [dict.popitem()](https://www.runoob.com/python3/python3-att-dictionary-popitem.html)返回并删除字典中的最后一对键和值。 |

### 集合

创建空集合时，用set()而不是{}，后者创建的是空字典

| [add()](https://www.runoob.com/python3/ref-set-add.html) | 为集合添加元素 |
| --- | --- |
| [clear()](https://www.runoob.com/python3/ref-set-clear.html) | 移除集合中的所有元素 |
| [copy()](https://www.runoob.com/python3/ref-set-copy.html) | 拷贝一个集合 |
| [difference()](https://www.runoob.com/python3/ref-set-difference.html) | 返回多个集合的差集 |
| [difference_update()](https://www.runoob.com/python3/ref-set-difference_update.html) | 移除集合中的元素，该元素在指定的集合也存在。 |
| [discard()](https://www.runoob.com/python3/ref-set-discard.html) | 删除集合中指定的元素 |
| [intersection()](https://www.runoob.com/python3/ref-set-intersection.html) | 传入可迭代对象，返回交集 |
| [intersection_update()](https://www.runoob.com/python3/ref-set-intersection_update.html) | 直接修改调用对象为所得的交集 |
| [isdisjoint()](https://www.runoob.com/python3/ref-set-isdisjoint.html) | 判断两个集合是否包含相同的元素，如果没有返回 True，否则返回 False |
| [issubset()](https://www.runoob.com/python3/ref-set-issubset.html) | 判断指定集合是否为该方法参数集合的子集 |
| [issuperset()](https://www.runoob.com/python3/ref-set-issuperset.html) | 判断该方法的参数集合是否为指定集合的子集 |
| [pop()](https://www.runoob.com/python3/ref-set-pop.html) | 随机移除元素 |
| [remove()](https://www.runoob.com/python3/ref-set-remove.html) | 移除指定元素 |
| [symmetric_difference()](https://www.runoob.com/python3/ref-set-symmetric_difference.html) | 返回两个集合中不重复的元素集合 |
| [symmetric_difference_update()](https://www.runoob.com/python3/ref-set-symmetric_difference_update.html) | 移除当前集合中在另外一个指定集合相同的元素，并将另外一个指定集合中不同的元素插入到当前集合中。 |
| [union()](https://www.runoob.com/python3/ref-set-union.html) | 返回两个集合的并集 |
| [update()](https://www.runoob.com/python3/ref-set-update.html) | 给集合添加元素 |
| [len()](https://www.runoob.com/python3/python3-string-len.html) | 计算集合元素个数 |

## 推导式

### 列表推导式

略

### 集合推导式

略

### 字典推导式

```python
# 键和值之间有确定关系
dt1 = {x : x**2 for x in range(5}

# 键和值之间无确定关系
lst = ['name', 'age']
tup = ('Bob', 20)
dt2 = {x : y for x, y in zip(lst, tup)}

# 用两个for会形成双重循环
dt3 = {x: y for x in lst for y in tup}
# 会把'name':'Bob','name':20,'age':'Bob','age':20依次放入，第1,3项被覆盖
```

### 无元组推导式的原因

见生成器

## 迭代器与生成器

### 迭代器

- iter(<可迭代对象>)
    
    返回一个迭代器
    
- next(<迭代器>)
    
    返回当前迭代器指向的对象
    
    迭代器向前进一步
    
    在已迭代完的情况下抛出StopIteration
    

python中的迭代器只可以往前，不可以后退

迭代器本身是一个可迭代对象，因为iter(it)会得到it本身

```python
# for循环本质是迭代
for i in range(5):
	print(i)
# 等价于
it = iter(range(5))
while True:
	try:
		i = next(it)
		print(i)
	except StopIteration:
		break
		
# 迭代器本身可迭代，iter(it)返回自身
lst = [1,2,3,4,5]
it = iter(lst)
next(it)
for i in it:
	print(i)

```

自定义类的迭代器，在可迭代对象改变后迭代器的迭代序列会不会改变，需要看自定义的iterator类的成员变量是可迭代对象还是其副本。而python内置的列表如果在改变后再使用迭代器会抛出RuntimeError

### 生成器

生成器是一种特殊的迭代器，有两种获取方法

- 生成器表达式
    
    除了用圆括号代替方括号，与列表推导式语法相同
    
    ```python
    # 使用生成器表达式获取生成器
    square_generator = (x**2 for x in range(1,6))
    
    # 生成器是特殊的迭代器，所以支持迭代器的所有操作
    # 打印迭代器当前指向的对象
    print(next(square_generator))
    # 使用生成器创建列表
    lst = list(square_generator) # 由于next会后移一位，所以lst不含有1
    ```
    
- yield
    
    用yield替代普通函数的return
    
    ```python
    def my_generator():
    	yield 1
    	yield 2
    	yield 3
    gen = my_generator() # gen是一个生成器
    for i in range(3):
    	print(next(gen))
    # 全部yield语句都执行完后，会抛出StopIteration异常
    
    ```
    
    如果生成器函数（只要出现了yield）中有return语句，执行到return时会抛出StopIteration，参数为return后面的值
    

## with语句

```python
file = open('example.txt', 'r')
try:
	content = file。read()
	print(content)
finally:
	file.close()
# 容易忘记关闭资源：如果没有 try-finally 块，可能会忘记调用 close()
# 代码冗长：简单的文件操作需要多行代码
# 异常处理复杂：需要手动处理可能出现的异常
```

使用with语句解决上述问题：

```python
with open('example.txt', 'r') as file:
	content = file.read()
	print(content)
# 完全等价于上面的try-finally实现
```

with后面也可以接多个对象，用逗号连接

## 函数

### 参数传递方式

python没有C++那样的值传递、引用传递等区别，python的参数传递就可以看作是将实参赋值给形参（注意python的赋值是直接指向同一块内存），函数内部操作是否会影响外部变量具体要根据是可变对象还是不可变对象具体分析

### 位置参数、关键字参数

```python
def foo(a, /, b, *, c, d):
	# 操作
	pass
# /前面的参数必须用位置参数传递
# *后面的参数必须用关键字参数传递
```

```python
def foo(a, b, c = 1):
	# 操作
	pass
# 定义函数时，有默认值的参数必须写在无默认值的后面
# 调用函数时，按位置传递的参数必须写在按关键字参数传递的前面，无默认值的必须有实参匹配，这与定义的要求相符
```

### 不定长参数

```python
# 不定长位置参数（以元组形式存入）
def foo(a, *args):
	for x in args:
		print(x)
		
# 不定长关键字参数（以字典形式存入）
def bar(**kwargs):
	for key, value in kwargs.items():
		# 操作
		pass

```

### lambda函数

```python
# 语法示例
f = lambda: 'Hello, world!'
print(f())

func = lambda a : a + 1
print(func(3))

add = lambda x, y : x + y
print(add(1,2))

```

- map(<function>, <iterable>, …)
    
    将function作用于iterable的每一个元素，返回一个遍历所得序列的迭代器
    
    如果function接收n个参数，那么后面就需要n个可迭代对象
    
    ```python
    numbers = [1, 2, 3, 4, 5]
    squared = list(map(lambda x: x**2, numbers))
    print(squared)  # 输出: [1, 4, 9, 16, 25]
    ```
    
- filter(<function>, <iterable>)
    
    function是接收一个参数且返回布尔值的函数，仅当返回的是True的时候iterable保留对应元素，返回所得序列的迭代器
    
    ```python
    numbers = [1, 2, 3, 4, 5, 6, 7, 8]
    even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
    print(even_numbers)  # 输出：[2, 4, 6, 8]
    ```
    
- reduce(<function>, <iterable>[, <initial>])
    
    用于对可迭代对象中的元素进行累积计算，最终得到一个单一结果
    function必须接收两个参数（前一个结果和当前参数）
    
    ```python
    from functools import reduce
     
    numbers = [1, 2, 3, 4, 5]
     
    # 使用 reduce() 和 lambda 函数计算乘积
    product = reduce(lambda x, y: x * y, numbers)
     
    print(product)  # 输出：120
    ```
    

## 装饰器

装饰器允许你动态地修改函数或类的行为，同时也可以用函数或类来实现

装饰器的语法使用 **@decorator_name** 来应用在函数或类的定义前，效果是：在装饰器作用下定义的函数func或类cls在定义结束后会执行**func = decorator_name(func)，cls = decorator_name(cls)**，这里的decorator可以是函数装饰器也可以是类装饰器，前者相当于**返回了另一个函数或类**，后者相当于**返回了装饰器类的一个实例**

Python 还提供了一些内置的装饰器，比如 **@staticmethod** 和 **@classmethod**，用于定义静态方法和类方法

### 函数装饰器

装饰函数：

```python
def decorator_function(original_function):
    def wrapper(*args, **kwargs):
        # 这里是在调用原始函数前添加的新功能
        before_call_code()
       
        result = original_function(*args, **kwargs)
       
        # 这里是在调用原始函数后添加的新功能
        after_call_code()
       
        return result
    return wrapper

# 使用装饰器
@decorator_function
def target_function(arg1, arg2):
    pass  # 原始函数的实现
```

装饰类：

```python
def log_class(cls):
    """类装饰器，在调用方法前后打印日志"""
    class Wrapper:
        def __init__(self, *args, **kwargs):
            self.wrapped = cls(*args, **kwargs)  # 实例化原始类
       
        def __getattr__(self, name):
            """拦截未定义的属性访问，转发给原始类"""
            return getattr(self.wrapped, name)
       
        def display(self):
            print(f"调用 {cls.__name__}.display() 前")
            self.wrapped.display()
            print(f"调用 {cls.__name__}.display() 后")
   
    return Wrapper  # 返回包装后的类

@log_class
class MyClass:
    def display(self):
        print("这是 MyClass 的 display 方法")

obj = MyClass()
obj.display()
```

### 类装饰器

装饰器作用于新定义的函数或类后，函数或类变为装饰器类的一个实例，之后再被调用或创建时，会触发类装饰器的__call__方法

```python
class SingletonDecorator:
    """类装饰器，使目标类变成单例模式"""
    def __init__(self, cls):
        self.cls = cls
        self.instance = None
   
    def __call__(self, *args, **kwargs):
        """拦截实例化过程，确保只创建一个实例"""
        if self.instance is None:
            self.instance = self.cls(*args, **kwargs)
        return self.instance

@SingletonDecorator
class Database:
    def __init__(self):
        print("Database 初始化")

db1 = Database()
db2 = Database()
print(db1 is db2)  # True，说明是同一个实例
```

### 内置装饰器

- @staticmethod：将方法定义为静态方法
- @classmethod：将方法定义为类方法，第一个参数是类本身
- @property：将方法转换为只读属性，使其可以像属性一样访问，意义在于直接操作成员变量无法做值合法性的检查，通过这种方式可以兼具语法的简洁和逻辑的完整

```python
class MyClass:
    @staticmethod
    def static_method():
        print("This is a static method.")

    @classmethod
    def class_method(cls):
        print(f"This is a class method of {cls.__name__}.")

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        self._name = value

# 使用
MyClass.static_method()
MyClass.class_method()

obj = MyClass()
obj.name = "Alice"
print(obj.name)
```

### 装饰器的堆叠

从下到上（从内到外装饰）依次执行

## 输入和输出

### 字符串格式化

见字符串-格式化

### 读取键盘输入

- input(<info>)
    
    打印info，读取键盘输入并返回字符串
    

### 读写文件

- open(<filename>, <mode>)

模式规律：在r, w, a的基础上可以增加b, +, b+。默认为r

|  | 权限 | 指针 | 若文件不存在 |
| --- | --- | --- | --- |
| r | 读 | 开头 | 抛出FileNotFoundError |
| w | 写（覆盖） | 开头 | 创建文件 |
| a | 写（追加） | 末尾 | 创建文件 |

|  | 意义 |
| --- | --- |
| b | 二进制 |
| + | 可读可写 |

假设已经创建了一个名为f的文件对象

- f.read(<size>)
    
    读取size字节的数据，返回字符串。如果省略size则全部读取
    
- f.readline()
    
    读取一行，返回字符串，包括’\n’
    
- f.readlines()
    
    读取所有行，返回每行字符串（包括’\n’）为元素构成的列表
    
- f.write(<content>)
    
    写入内容（不会自动加’\n’），返回写入的字符数
    
- f.writelines(<seq>)
    
    将字符串序列写入（不会自动加’\n’）
    
- f.flush()
    
    在 Python 进行文件写入操作时，为了提高效率，并不是每次调用write等函数就立刻写入磁盘文件，而是先将数据存储在缓冲区中，等缓冲区满了或者文件关闭时，才会将缓冲区的数据真正写入文件。如果需要数据立刻写入（比如持续记录日志信息，希望实时看到写入的内容时）可以调用
    
- f.tell()
    
    返回当前读写的位置，即文件指针的位置（从文件开头开始的字节数偏移量）
    
- f.seek(offset, from_what)
    
    移动文件指针到指定位置。
    
    offset 表示相对于 whence 参数的偏移量，from_what 的值（默认为0），0表示开头，1表示当前位置，2表示文件的结尾，例如：
    
    - seek(x,0) ： 从起始位置即文件首行首字符开始移动 x 个字符
    - seek(x,1) ： 表示从当前位置往后移动x个字符
    - seek(-x,2)：表示从文件的结尾往前移动x个字符
- f.close()
    
    关闭文件并释放资源
    

## 错误与异常

### 异常处理结构

- try
- except
    
    except <异常类型(多个则逗号连接)>:
    
    如果需要相应的异常实例，异常类后面接as和实例名
    
    最后一个except字矩可以忽略变量名，作为通配符，可以使用这种方法打印一个错误信息，然后再次把异常抛出
    
- else
    
    无异常时执行
    
- finally
    
    无论有无异常都会执行
    

### 抛出异常

- raise <异常实例>
    
    异常实例是异常类的构造函数的调用
    

### 内置异常类及其继承关系

```
BaseException  
├─ SystemExit        # sys.exit() 触发的退出异常
├─ KeyboardInterrupt # Ctrl+C 等中断触发
├─ GeneratorExit     # 生成器关闭时触发
└─ Exception         # 常规可捕获异常的基类
   ├─ StopIteration  # 迭代器耗尽（如 for 循环结束）
   ├─ ArithmeticError
   │  ├─ ZeroDivisionError  # 除零错误
   │  ├─ OverflowError      # 数值溢出
   │  └─ FloatingPointError # 浮点运算错误
   ├─ LookupError
   │  ├─ IndexError   # 列表/元组等索引越界
   │  └─ KeyError     # 字典键不存在
   ├─ OSError
   │  ├─ FileNotFoundError  # 文件不存在
   │  ├─ PermissionError    # 权限不足
   │  └─ ConnectionError    # 网络连接错误（子类含超时、拒绝等）
   ├─ TypeError       # 类型不匹配（如字符串+数字）
   ├─ ValueError      # 值无效（如 int('abc')）
   ├─ RuntimeError    # 运行时通用错误（无更细分类型时用）
   └─ CustomError     # 你自定义的异常（继承自 Exception 或子类）
```

自定义异常类时，继承Exception类

## 类

### 私有成员

无论是变量还是函数，名称以’__’开头则不可在外部直接访问（防小人不防君子，仍有办法在外部访问）

### 专有方法

- **__init__ :** 构造函数，在生成对象时调用
- **__del__ :** 析构函数，释放对象时使用
- **__repr__ :** 打印，转换
- **__setitem__ :** 按照索引赋值
- **__getitem__:** 按照索引获取值
- **__len__:** 获得长度
- **__cmp__:** 比较运算
- **__call__:** 函数调用
- **__add__:** 加运算
- **__sub__:** 减运算
- **__mul__:** 乘运算
- **__truediv__:** 除运算
- **__mod__:** 求余运算
- **__pow__:** 乘方

# 命名空间、作用域

## 命名空间

命名空间(Namespace)是从名称到对象的映射，大部分的命名空间都是通过 Python 字典来实现的

- **内置名称（built-in names**）， Python 语言内置的名称，比如函数名 abs、char 和异常名称 BaseException、Exception 等等。
- **全局名称（global names）**，模块中定义的名称，记录了模块的变量，包括函数、类、其它导入的模块、模块级的变量和常量。
- **局部名称（local names）**，函数中定义的名称，记录了函数的变量，包括函数的参数和局部定义的变量。（类中定义的也是）

Python 的查找顺序为：**局部的命名空间 -> 全局命名空间 -> 内置命名空间**

## 作用域

作用域就是一个 Python 程序可以直接访问命名空间的正文区域

有四种作用域：

- **L（Local）**：最内层，包含局部变量，比如一个函数/方法内部。
- **E（Enclosing）**：包含了非局部(non-local)也非全局(non-global)的变量。比如两个嵌套函数，一个函数（或类） A 里面又包含了一个函数 B ，那么对于 B 中的名称来说 A 中的作用域就为 nonlocal。
- **G（Global）**：当前脚本的最外层，比如当前模块的全局变量。
- **B（Built-in）**： 包含了内建的变量/关键字等，最后被搜索。

LEGB 规则（Local, Enclosing, Global, Built-in）：Python 查找变量时的顺序是： **L –> E –> G –> B**。

### global关键字、nonlocal关键字

当内部作用域想要修改外部作用域的变量时，使用global或nonlocal，分别对应了前面提到的Global和Enclosing作用域

```python
num = 1
def fun1():
    global num  # 需要使用 global 关键字声明
    print(num) 
    num = 123
    print(num)
fun1()
print(num)

def outer():
    num = 10
    def inner():
        nonlocal num   # nonlocal关键字声明
        num = 100
        print(num)
    inner()
    print(num)
outer()
```

# 模块

## os

```python
import os
```

- os.getcwd()
    
    返回当前工作目录
    
- os.chdir(path)
    
    改变当前工作目录至path
    
- os.listdir(path)
    
    列出指定目录中所有文件和子目录，若不提供path则默认为当前工作目录
    
- os.mkdir(path)
    
    创建新目录，若存在则抛出异常
    
- os.rmdir(path)
    
    删除空目录，若不为空则抛出OSError异常
    
- os.remove(path)
    
    删除一个文件，若不存在会抛出FileNotFoundError异常
    
- os.rename(src, dst)
    
    重命名文件或目录
    
- os.getenv(key)
    
    返回指定环境变量的字符串，若不存在返回None
    
- os.system(command)
    
    在操作系统的 shell 中执行命令，命令执行后，返回命令的退出状态