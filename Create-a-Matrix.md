You can create matrices in different ways by using the functions in the Matrix package.
# Create a Custom Matrix
You can create a matrix with the values you give by creating a new object.

```go
customMatrix := matrix.Matrix{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}} // 3x3 Matrix
```
As a result, you have a 3x3 matrix of the values you provided. You can access all the methods of the Matrix package through this object.
You can use the Print command instead of the fmt package for printing in the terminal. Thus, you can make the matrix you have obtained look more regularly.
```go
customMatrix.Print()
```
<table>
  <tr>
    <td>1</td>
    <td>2</td> 
    <td>3</td>
  </tr>
  <tr>
    <td>4</td>
    <td>5</td> 
    <td>6</td>
  </tr>
  <tr>
    <td>7</td>
    <td>8</td> 
    <td>9</td>
  </tr>
</table>

# Create a Zero Matrix
```go
func Zeros(row_count, col_count int) Matrix
```

The 'Zeros' function can be used to create a matrix of the desired size and all values of 0.

```go
zeroMatrix := matrix.Zeros(4, 4)
```
<table>
  <tr>
    <td>0</td>
    <td>0</td> 
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td> 
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>0</td> 
    <td>0</td>
    <td>0</td>
  </tr>
<tr>
    <td>0</td>
    <td>0</td> 
    <td>0</td>
    <td>0</td>
  </tr>
</table>

# Create a Matrix With a Specific Value

```go
func GenerateRand(row_count, col_count int) Matrix
```
The Generate function can be used to create a matrix with desired size and given value.

```go
ones := matrix.Generate(2, 2, 1)
```
<table>
  <tr>
    <td>1</td>
    <td>1</td> 
  </tr>
  <tr>
    <td>1</td>
    <td>1</td> 
  </tr>
</table>

# Create a Matrix of Random Values

```go
func GenerateRand(row_count, col_count int) Matrix
```
The GenerateRand function can be used to create a matrix of desired size and random values.
```go
random := matrix.GenerateRand(2, 2)
```

<table>
  <tr>
    <td>60.49</td>
    <td>94.05</td> 
  </tr>
  <tr>
    <td>66.45</td>
    <td>43.77</td> 
  </tr>
</table>

# Create a Unit Matrix

```go
func UnitMatrix(row_count, col_count int) Matrix
```
UnitMatrix function can be used to create a Unit matrix of desired size.

```go
unit := matrix.UnitMatrix(3, 3)
```

<table>
  <tr>
    <td>1</td>
    <td>0</td> 
    <td>0</td> 
  </tr>
  <tr>
    <td>0</td>
    <td>1</td> 
    <td>0</td> 
  </tr>
  <tr>
    <td>0</td>
    <td>0</td> 
    <td>1</td> 
  </tr>
</table>



