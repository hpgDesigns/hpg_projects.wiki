## Description

matrix_set(type, matrix);

## Parameters

| Parameter | Description                                   |
| --------- | --------------------------------------------- |
| type      | The type of matrix to get the values of ([_Matrix Type Constants_)](Matrix_get "wikilink")|
| matrix    | the matrix data as an array (_matrix array_)

## Return Values

**returntype**: Returns...

## Example Call

``` edl
matrix_set(matrix_world, m_array);
```
This code sets the values of the current world matrix to those stored in an array matrix "m_array".