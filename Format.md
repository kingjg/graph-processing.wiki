### 1.Coordinate Format(COO)：

起点、终点、值的三元组

### 2.Diagonal Storage Format(DIA)：

存储矩阵每列代表稀疏矩阵的一条对角线

### 3.Compressed Sparse Row Format(CSR)：

三个数组存储稀疏矩阵，存储顺序按照从左到右，从上到下的顺序

    （1）column indices：元素的列号
    （2）values：元素的值
    （3）row offsets：每行第一个元素在values中的偏移

### 4.Compressed Sparse Column Format(CSC):

与CSR一样，不过将行变成列

### 5.ELLPACK(ELL)：

两个行数与稀疏矩阵相等的矩阵分别存储列号和值，这种存储方式当某一行元素特别多时会有很大浪费

### 6.Hybrid(HYB)：

COO与ELL的结合，例如ELL存时一行特别多，将多出的部分用COO存储

### 7.Block Compressed Sparse Row Format(BSR):

存储压缩矩阵，用四个数组

    （1）values：值
    （2）columns：每个非零块在压缩矩阵的列数
    （3）pointerB：压缩矩阵中每行的非零块起始位置
    （4）pointerE：压缩矩阵中每行的非零块终止位置

### 8.Skyline Storage Format(SKS):

用于存储三角，适合于稀疏矩阵的Cholesky分解或LU分解，用于解线性方程组
