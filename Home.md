# Documentation

| Class | Description |
| ----- | ----------- |
| [DenseMatrix](https://github.com/Johnnoe2618/large-linear-algebra/wiki/DenseMatrix) | A Dense Matrix class that internally represents values as a contiguous array | 
| [SparseMatrix](https://github.com/Johnnoe2618/large-linear-algebra/wiki/SparseMatrix) | A matrix representation using an Array of Arrays representation, where each non-zero is represented using a value-column_index pair |
| [VectorN](https://github.com/Johnnoe2618/large-linear-algebra/wiki/VectorN) | An arbitrarily-sized vector for multiplication with the Matrices. |
| [SparseMatrixCoordinate](https://github.com/Johnnoe2618/large-linear-algebra/wiki/SparseMatrixCoordinate) | A value representing a single non-zero in a SparseMatrix. This format is not used internally, but can be generated using the SparseMatrix.to_coordinate_array() function. |