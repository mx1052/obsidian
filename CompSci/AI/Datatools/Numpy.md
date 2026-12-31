[Numpy Documents](https://numpy.org/doc/stable/)

`NumPy is the fundamental package for scientific computing in Python. It is a Python library that provides a multidimensional array object, various derived objects (such as masked arrays and matrices), and an assortment of routines for fast operations on arrays, including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation and much more.`

## 一、什么是View

View指一个**共享底层数据缓冲区的新数组对象**。它不复制数据，只是用不同的形状、步长或 dtype 去"看"同一块内存。修改view会影响原数组。 

**核心特点:**

- 不复制数据，创建view几乎不占额外的内存，速速快。
- 共享内存，修改view中的数据会改变原数组（反之亦然）。
- 独立元数据，view有自己的shape、strides、dtype等属性，但是数据指针指向同一块内存。

与View对应的是Copy（副本）。  

**如何判断是View还是Copy？**  

使用np.shares_memory(a, b)检查是否共享内存。  


## 二、创建数组

`1. np.array()`
numpy.array(object, dtype=None, copy=True, order='K', subok=False, ndmin=0)  
- object可以是列表、数组、嵌套列表、另一个数组等。  
- copy默认为true、总是复制数据。  
与np.asarray()的区别：np.asarray()默认的copy是false，如果输入已经是ndarray且dtype匹配，直接返回原数组。   

`2. np.arange()`   
numpy.arange([start, ] stop, [step, ] dtype=None)    

`3. np.linspace()`   
用于在指定区间内生成**指定数量**的均匀间隔数字。  
np.linspace(start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0)    

`4. np.logspace()`  
用于生成**对数刻度**上均匀间隔的数值。它本质上是在指数上做 `linspace`，再以指定底数取幂，常用于科学计算中跨越多个数量级的数据点。  
np.logspace(start, stop, num=50, endpoint=True, base=10.0, dtype=None, axis=0)    

`5. np.random()`   

`np.zeros()`  
`np.ones()`  
`np.empty()`   
np.column_stack    
把多个一维或二维数组**按列拼接**成一个二维数组：每个输入变成结果的一列。
核心行为：
1. 一维数组 -> 每列；
2. 二维数组 -> 按列横向拼接，相当于np.hstack；
3. 

np.vstack()
np.hstack()

`np.eye()`

单位矩阵：对角线为1，其他都为0的矩阵。eye是生成单位矩阵的函数。  
numpy.eye(N, M=None, k=0, dtype=<class 'float'>, order='C', *, like=None)  

`np.identify()`


## 三、数组属性

ndarray.ndim  # 返回ndarray维度N  
ndarray.dtype  # 返回ndarray的  
ndarray.shape  # 返回数组的形状  
ndarray.size  # 返回数组元素个数  
ndarray.itemsize  # 返回数组单个元素的内存大小  
ndarray.nbytes  # 返回数组总的大小  
**计算公式：** `ndarray.nbytes = ndarray.size * ndarray.itemsize`  

## 四、数组变形

## 五、数组索引与切片
**核心原则：**
1. 标量整数消轴；
2. 切片、省略号保留轴；
3. None 增轴；
4. 单个花式索引保留轴，多个花式索引可能合并降维；
5. 整数组布尔索引返回一维，按轴布尔索引保留其他轴，布尔标量索引增轴。
### 花式索引

## 六、广播机制
**什么时候会触发广播机制？**  

numpy在进行逐元素运算(+, - , , / , ** )时，自动把形状不同的数组“逻辑扩展”

