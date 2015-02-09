This page describes how to compile and run your homework problems. It assumes you have already installed cuda-edu and that you are in a Terminal and within the cuda-edu installation directory.

To better understand the mp directory structure and to learn the identity/directory of a given MP, please refer to the [MP Identity Reference](https://github.com/sean-dougherty/cuda-edu/wiki/MP-Identity-and-Logical-Name).

## Run MP0 (Device Query)
First, move into the mp0 directory:
```
cd mp/0
```
Alternatively, we could have changed to that directory via its logical name:
```
cd mp-named/device-query
```
Note that this directory contains a file named *mp.cu*, which is the code that you'll see on WebGPU.

Now execute the *run* script, which will compile the source, if necessary, and execute the program:
```
./run
```

This should produce output like the following:
```
../../dev/bin/educc-cu2cpp mp.cu > .mp.cu-cu2cpp.cpp
/usr/bin/clang++ -I../../dev/include -o mp .mp.cu-cu2cpp.cpp -O0 -fopenmp -lpthread -std=c++11 -g -Wall -lrt
../../dev/bin/educc-ast -I../../dev/educc/ast .mp.cu-cu2cpp.cpp > .mp.cu-ast.cpp
/usr/bin/clang++ -I../../dev/include -o mp .mp.cu-ast.cpp -O0 -fopenmp -lpthread -std=c++11 -g -Wall -lrt
There is 1 device supporting CUDA
Device 0 name: cuda-edu fake device
 Computational Capabilities: 3.0
 Maximum global memory size: 4294770688
 Maximum constant memory size: 65536
 Maximum shared memory size per block: 49152
 Maximum threads per block: 1024
 Maximum block dimensions: 1024 x 1024 x 64
 Maximum grid dimensions: 2147483647 x 65535 x 65535
 Warp size: 32
```

## Run MP1 Stub (Vector Addition)
The file cuda-edu/mp/1/mp.cu is only the skeleton code found on WebGPU, so it won't succeed
until you've added the necessary code. Even with the code, though, it's possible to compile
and run it. First, let's compile:
```
cd ../1
make
```

Next, let's try running against all the datasets:
```
./run all
```
*Note: you don't need to explicitly call 'make'. 'run' will do it for you.*
This should produce output like the following:

```
../../dev/bin/educc-cu2cpp mp.cu > .mp.cu-cu2cpp.cpp
/usr/bin/clang++ -I../../dev/include -o mp .mp.cu-cu2cpp.cpp -O0 -fopenmp -lpthread -std=c++11 -g -Wall -lrt
mp.cu:16:13: warning: unused variable 'deviceOutput' [-Wunused-variable]
    float * deviceOutput;
            ^
mp.cu:15:13: warning: unused variable 'deviceInput2' [-Wunused-variable]
    float * deviceInput2;
            ^
mp.cu:14:13: warning: unused variable 'deviceInput1' [-Wunused-variable]
    float * deviceInput1;
            ^
3 warnings generated.
../../dev/bin/educc-ast -I../../dev/educc/ast .mp.cu-cu2cpp.cpp > .mp.cu-ast.cpp
/usr/bin/clang++ -I../../dev/include -o mp .mp.cu-ast.cpp -O0 -fopenmp -lpthread -std=c++11 -g -Wall -lrt
---
--- TESTING DATASET data/0
---
The input length is 64
ERROR! ../../dev/include/eduwb.h:304: Results mismatch at index 0. Expected 3.6, found 0.
./run: line 21: 12474 Aborted                 (core dumped) $CMD $x
```

You don't have to run against all datasets every time. You can, for example, run only
the third dataset like:

```
./run 3
```

which produces:
```
[laptop /tmp/cuda-edu/mp/1]$ ./run 3
make: `mp' is up to date.
---
--- TESTING DATASET data/3
---
The input length is 100
ERROR! ../../dev/include/eduwb.h:304: Results mismatch at index 0. Expected 103.558, found 0.
./run: line 21: 12486 Aborted                 (core dumped) $CMD $x
```

## run script help
If you want a usage on using the run script, type the following in your terminal:
```
./run -h
```

This will produce a message similar to the following:
```
usage: ./run [-gpsh] data_index

DESCRIPTION
   Compiles and executes mp.cu for the given data_index. data_index may be an
integer or 'all'.

OPTIONS
  -g     Run with debugger
  -p     Disable debugger plugin
  -s     Using only 1 OS thread
  -h     Show this message

EXAMPLES
  Run against dataset 0:
     ./run 0

  Run against dataset 1 using debugger:
     ./run -g 1

  Run against dataset 1 using debugger without plugin:
     ./run -gp 1

```

## Running with a debugger
Before you start debugging your homework, please see the [page on using a debugger](https://github.com/sean-dougherty/cuda-edu/wiki/Running-with-a-debugger).