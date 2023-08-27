# SparseMatrixCoordinate Documentation
## Description
A value representing a single non-zero in a SparseMatrix. This format is not used internally, but can be generated using the SparseMatrix.to_coordinate_array() function.

## Properties
|Property| Description|
|---|---|
| row | The row index within the SparseMatrix. |
| column | The column index within the SparseMatrix. |
| value | The value of the non-zero within the SparseMatrix. |