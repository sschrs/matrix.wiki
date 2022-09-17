# Mathematical Operations Between Matrices
## Adding Matrices
```go
func (matrix Matrix) Add(mx Matrix) Matrix
```
The Add function is used to add the two matrices. and it returns the result matrix.For adding, the two matrices must be the same size. Otherwise, the program is terminated with panic.
```go
mx1 := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
mx2 := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
resultMatrix := mx1.Add(mx2)
```

## Subtracting Matrices
```go
func (matrix Matrix) Subtract(mx Matrix) Matrix
```
Subtract function is used to extract the matrices and returns the result matrix. For subtraction, the two matrices must be the same size. Otherwise, the program is terminated with panic.
```go
mx1 := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
mx2 := matrix.Matrix{{9, 8, 7}, {6, 5, 4}, {3, 2, 1}}
resultMatrix := mx1.Subtract(mx2)
```

## Matrix Multiplication
```go
func (matrix Matrix) Dot(mx Matrix) Matrix
```
The Dot function is used to multiply the matrices and returns the result matrix. The number of columns of the first matrix and the number of rows of the second matrix must be the same for the operation to be performed. If not, the program is terminated with panic.
```go
mx1 := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
mx2 := matrix.Matrix{{9, 8}, {6, 5}, {3, 2}}
resultMatrix := mx1.Dot(mx2)
```

# Mathematical Operations Between Matrices and Numbers

## Summing a Number with Matrix Values (Plus)
```go
func (matrix Matrix) Plus(value Col) Matrix
```
The plus function sums a given number with all the values in the matrix and returns the result matrix.

```go
mx := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
resultMatrix := mx.Plus(10)
```

## Subtracting a Number from the Values in the Matrix (Minus)
```go
func (matrix Matrix) Minus(value Col) Matrix
```
The minus function subtracts a given number from all values in the matrix and returns the result matrix.
```go
mx := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
resultMatrix := mx.Minus(10)
```

## Multiply a Number with a Matrix
```go
func (matrix Matrix) Multiply(value float64) Matrix
```
The Multiply function multiplies a given number with the values in the matrix and returns the resulting matrix.
```go
mx := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}
resultMatrix := mx.Multiply(10)
```










