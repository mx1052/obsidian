[Numpy Documents](https://numpy.org/doc/stable/)

`NumPy is the fundamental package for scientific computing in Python. It is a Python library that provides a multidimensional array object, various derived objects (such as masked arrays and matrices), and an assortment of routines for fast operations on arrays, including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation and much more.`

## 1.  Create Ndarray

`np.array()`
`np.arange()` 
`np.linspace()` 
`np.logspace()`
`np.random()`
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


## 2.  Attributes
nd.ndim # 返回ndarray维度N  
nd.dtype # 返回ndarray的

## 3. Transform Shapes

## 4. Indexing And Slicing
**核心原则：**
1. 标量整数消轴；
2. 切片、省略号保留轴；
3. None 增轴；
4. 单个花式索引保留轴，多个花式索引可能合并降维；
5. 整数组布尔索引返回一维，按轴布尔索引保留其他轴，布尔标量索引增轴。
### Fancy Indexing

