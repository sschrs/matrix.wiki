# General Structure
The substructure and types that make up a matrix are as follows:
```go
type Col float64
type Row []Col
type Matrix []Row
```
Ultimately, all values that make up a matrix are of type float64 and appropriate conversions can be made.