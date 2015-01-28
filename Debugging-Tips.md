# Debugging Tips

This document provides advice on how to debug your homework within cuda-edu. It currently assumes that you'll be using a command-line debugger. In the future, a similar document will be made for GUI debuggers.

## Single-Threaded Debugging

By default, cuda-edu will use multiple OS threads to execute your kernel -- typically one thread per CPU core. This is generally desirable, in that it will reduce execution time and allow you to test code that uses functions like *atomicAdd()*. However, it can make debugging difficult to have multiple threads hitting a breakpoint in your kernel. To limit the number of OS threads to one, you can either use the *-s* flag of the *run* script, or you can use an environment variable, e.g.:
```
export EDU_CUDA_THREAD_COUNT=1
```

## Pointer Guards

When cuda-edu converts your Cuda source code into C++, it inserts code that protects your pointers with "guards". Guards intercept your requests to dereference a pointer and query the cuda-edu memory system to determine if the dereferenced address is valid. A declaration in your original code like:
```
float *host_src;
```
will be converted into something like:
```
edu::guard::ptr_guard_t<float> host_src;
```
When you look at *host_buffer* in your debugger, it'll look something like the following:
```
{ptr = 0x8066018, buf = {addr = 0x8066018, len = 256, space = edu::mem::MemorySpace_Host, alloced = true}}
```
The meaning of the fields are as follows:
+ *ptr*: The actual pointer value, just as it would be in your untranslated code.
+ *buf*: The buffer within which the pointed to memory resides (e.g. something you malloc'ed).
+ *buf::addr*: Starting address of buffer.
+ *buf::len*: Length of the buffer in bytes.
+ *buf::space*: Where the buffer resides (host/device).
+ *buf::alloced*: Whether or not this is a dynamically allocated buffer (versus a global variable).

## Array Guards ##
Similar to pointers, cuda-edu will wrap your arrays in guards. For example, the following declaration in your original code:
```
float x[4][4];
```
would be converted by cuda-edu into:
```
edu::guard::array2_guard_t<float, 4, 4> x;
```
When printed out in your debugger, it will look something like the following:
```
{data2 = {{data = {0, 0, 0, 0}}, {data = {0, 0, 0, 0}}, {data = {0, 0, 0, 0}}, {data = {0, 0, 0, 0}}}}
```
*data2* is the 2-dimensional data in the array guard, and each *data* field is a 1-dimensional array guard. The array elements are layed out in memory exactly as if the guards weren't present. That is, the guards don't effect the memory footprint.