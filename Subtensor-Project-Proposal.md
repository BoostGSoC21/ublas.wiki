# Subtensor

## About

This project aims to add `subtensor` in the existing `tensor` implementation in Boost.uBLAS. The tensor implementation does not allow the user to take arbitrary tensor slices and use them in expressions. These slices only represent but do not own the parent tensor from which they were created. The project aims to provide the following functionality as illustrated in this piece of code.

```c++
auto ts = dynamic_tensor<float>{3, 4, 5, 20};
auto subts = ts(2, slice(0, end), slice(2, 4), 0);
```

The above expression creates a `subtensor` of the `tensor` ts where the entries `i`,`j` correspond to index 2 in the first dimension of `ts`, index `i` in the second dimension, `j+2` in the third dimension, and `0` in the fourth dimension.

The created `subtensor` `subts` only reference the elements held by `ts` as a view, and elements of `ts` are not copied. Moreover, the created `subtensor` has to behave exactly like a `tensor` in expressions. That means that on reassigning:

```c++
subts = a; // where a is a tensor with the same extents

// Creates a copy tss of subtensor ts
// Both instances have the same order and dimensions
// Tensor elements are not copied
auto tss = ts;
```

Here since `subts` is only a view-type over the elements of `ts`, therefore the elements of `ts` that were referenced by `subts` would change and be reassigned to the values of `a`.  This is similar to slicing in languages such as `python(Numpy)` and `Matlab`.

 Currently, the focus is developing the `subtensor` as a view engine for the tensor type that would reference another tensor. The current implementation(**Note:** This is currently a work in progress and in no way is the final implementation) is as follows:

```c++
// The template params are the parent tensor engine type
// and a tag signifying the read_write/read_only nature of the subtensor
template <typename E, typename RT> 
struct subtensor_engine;
```

The `subtensor_engine` shall derive the `extents`, `layout` from the parent `tensor`.  This way, we can guarantee a subtensor in all cases would behave exactly as `tensor` as it is actually a  `tensor`.

## Difference from previous implementation



## Auxiliary types

To have expressiveness in creating `subtensors`. There must be a way to create tensor slices(`subtensors`) that are easy to reason and think about. This is where auxiliary types such as `slice` and `strides` come in place. `slice` and `strides` make the library more expressive and user programs more concise and easy to code and understand. As shown above, This relatively verbose syntax for slicing was preferred over other approaches, because slicing needs can
vary substantially across different domains.

## Boost.uBLAS

As highlighted above, tensor slicing and creating `subtensors` are integral to a linear algebra library. And it would allow for complex expression to be written using less code, and programmers can focus on solving problems.