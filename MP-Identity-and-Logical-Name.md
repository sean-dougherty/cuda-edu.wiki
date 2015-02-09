Each homework assignment (MP) has a unique ID number as well as a logical name. The ID is dictated by the internals of WebGPU and doesn't necessarily map in an intuitive way to the weekly progression of homework assignments. For this reason, cuda-edu provides logical directories with intuitive names that will map to the ID directories via a symbolic link.

MPs can be located by their ID in the *mp/* directory, while they can be located by their logical name in the *mp-named/* directory.

The following table contains the mapping of ID to logical name:

| Week | ID  | Logical Name                |
|-----:| ---:|---------------------------- |
|    1 |   0 | device-query                |
|    1 |   1 | vector-addition             |
|    2 |   2 | basic-matrix-multiplication |
|    2 |   3 | tiled-matrix-multiplication |
|    3 |   6 | image-convolution           |
|    4 |   4 | list-reduction              |
|    5 |   5 | list-scan                   |
|    6 |  11 | histogram                   |