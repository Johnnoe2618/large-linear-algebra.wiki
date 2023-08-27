#VectorN Documentation
## Description
An arbitrarily-sized vector for multiplication with the Matrices, and vector algebra.

## Methods
|Method|Description|
|----|----|
|**Static Methods**||
| static VectorN filled(value, size) | Returns a new vector of the size, with values filled with the value. |
| static VectorN from_packed_array(from) | Takes in a PackedFloat64Array, and creates a vector from it. |
| **Data Manipulation**||
| VectorN clone() | Returns an identical copy of the vector. |
| void resize(size) | Truncates or expands the vector to the desired size. |
| int get_size() | Returns the size of the vector. |
| void set_element(index, value)| Sets the value corresponding to the vector index. |
| double get_element(index)| Returns the value at the index. |
|**Algebra Methods**||
| double dot(other) | Takes another VectorN, and performs a dot product, and returns the value. |
| void normalise() | Normalises the vector in-place. |
| VectorN add(other)| Adds two VectorN's, returning a VectorN. |
| VectorN subtract(other)| Subtracts the two VectorN's. |
| void add_in_place(other)| Performs an in-place addition. |
| void subtract_in_place(other)| Subtracts the other from the vector, in-place. |
| void add_multiple_in_place(other, multiple) | If 'A' is the vector being mutated, then this performs A += other * multiple. |
| void multiply_scalar_in_place(scalar) | Does an in-place scalar multiplication. If a copy is desired, use ``vector.clone()``|
| double length_squared() | Calculates the squared length of the vector, and returns it. |
| double length() | Calculates the length of the vector, and returns it. |
| DenseMatrix column_vector() | Returns a DenseMatrix that is equivalent to the column vector of the vector. |
| DenseMatrix row_vector() | Returns a DenseMatrix that is equivalent to the row vector of the vector. |
| PackedFloat64Array to_packed_array() | Returns the vectors values as a PackedFloat64Array. |
