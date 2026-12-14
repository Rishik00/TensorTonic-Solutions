# Vector Addition

Vector addition is an element-wise operation in which corresponding elements of two vectors are added together to produce a third vector of the same length.

For two input vectors,

$$
A = [1, 2, 3, 4]
$$

$$
B = [5, 6, 7, 8]
$$

the resulting vector is

$$
C = [6, 8, 10, 12]
$$

Each element of the output can be computed independently. Computing the first element requires no information about the remaining elements. This independence makes vector addition a natural starting point for learning parallel programming.

## Parallel execution on a GPU

A conventional sequential loop processes one pair of elements at a time. A GPU can distribute these computations across many threads, allowing multiple elements to be processed simultaneously.

A **kernel** is a function that runs on the GPU. When a kernel is launched, multiple threads execute the same function, each with its own identity and local variables.

For vector addition, each thread can be responsible for a different element of the output vector.

## Threads, blocks and grids

CUDA organizes execution into three levels.

- **Thread** is an individual execution of a kernel.
- **Block** is a group of threads that can cooperate and share memory within the block.
- **Grid** is the collection of all blocks created by a single kernel launch.

Threads are numbered locally within each block, starting from zero. Since every block has its own thread numbering, a thread's local position alone is insufficient to identify its position in the entire vector.

For a vector of eight elements distributed across two blocks of four threads each, the mapping looks like this.

| Block | Local thread | Vector index |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 0 | 2 | 2 |
| 0 | 3 | 3 |
| 1 | 0 | 4 |
| 1 | 1 | 5 |
| 1 | 2 | 6 |
| 1 | 3 | 7 |

The block determines which portion of the vector a thread belongs to, while its local position determines the element within that portion.

## Why boundary checks matter

The length of a vector is not always divisible by the number of threads in a block.

For a vector containing 1,000 elements and a block size of 256 threads, four blocks are needed.

$$
4 \times 256 = 1024 \text{ threads}
$$

Only 1,000 threads have valid elements to process. The remaining 24 threads correspond to positions outside the allocated arrays.

Accessing these positions can cause incorrect results or illegal memory accesses. This is why CUDA kernels must account for the difference between the number of threads launched and the number of elements available.

## Memory access

The input and output vectors are stored in **global memory**, a region of GPU memory accessible to all threads.

For every output element, a thread needs to perform three memory operations.

- Read one element from the first vector.
- Read the corresponding element from the second vector.
- Write their sum to the output vector.

When neighboring threads access neighboring memory locations, the GPU can combine their requests into fewer memory transactions. This is known as **memory coalescing**.

Vector addition performs very little arithmetic compared with the amount of data it transfers. For sufficiently large vectors, its performance is therefore typically limited by memory bandwidth.