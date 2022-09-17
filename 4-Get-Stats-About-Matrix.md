# Shape (Matrix Size)
```go
func (matrix Matrix) Shape() map[string]int
```
The Shape function is used to get the number of rows and columns of a matrix. It returns a map with the values of "rows" and "cols".
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
rowNumber := mx.Shape()["rows"]
colNumber := mx.Shape()["cols"]
```

# Sum
```go
func (matrix Matrix) Sum() float64
```
Sum function returns the sum of the values in the matrix.
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
sum := mx.Sum() //45
```

# Mean
```go
func (matrix Matrix) Mean() float64
```
Mean returns the mean of the values in the matrix.
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
mean := mx.Mean() //5
```

# Variance
```go
func (matrix Matrix) Variance() float64
```
Variance function returns the variance of the values in the matrix.
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
variance := mx.Variance()
```

# Standard Deviation
```go
func (matrix Matrix) Std() float64
```
Std function returns the standard deviation of the values in the matrix.
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
sd := mx.Std()
```

# Max
```go
func (matrix Matrix) Max() float64
```
Max function returns the max value of matrix
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
max := mx.Max()
```

# Min
```go
func (matrix Matrix) Min() float64
```
Min function returns the min value of matrix
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
min := mx.Min()
```

# Determinant
```go
func (matrix Matrix) Det() float64
```
Det function returns determinant of the matrix
```go
mx := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
det := mx.Det()
```







