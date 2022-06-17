## Description

matrix_get(type)

This function returns an [array](Arrays "wikilink") of 16 values, corresponding to a given 4x4 matrix type.

## Parameters

| Parameter | Description                                           |
| --------- | ----------------------------------------------------- |
| type      | The type of matrix to get (see the _constants_ listed)|



## Matrix types Constants list

| Constant         |  Description                             |
|------------------|------------------------------------------|
|matrix_view       | the current view  matrix                 |
|matrix_projection | the current projection matrix            |
|matrix_world      | the current world matrix                 |



## Return Values

**returntype**: Returns...

## Example Call

``` edl
some_array = matrix_get(matrix_view);
```

