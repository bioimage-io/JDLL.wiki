# JDLL tensors

JDLL implements its own agnostic tensors that act as a vehicle to communicate between the main Java software and the Java Deep Learning framework.

Thanks to the agnostic tensors the main program does not have to deal with the creation of different tensors depending on the DL framework, unifying the task.

Agnostic tensors use ImgLib2 `RandomAccessibleInterval`s as the backend to store the data. ImgLib2 provides an all-in-Java fast and lightweight framework to handle the data and communicate with particular Deep Learning frameworks.
The creation of tensors in the main program side is reduced to the creation of ImgLib2 `RandomAccessibleInteval`s (or objects that extend them).

Once the ImgLib2 object is created, the creation of a JDLL tensor is simple. In addition to the data as ImgLib2 it requires the name of the tensor and the axes order of the tensor (as defined in the `rdf.yaml`).

An example would be:

```java
RandomAccessibleInterval<FloatType> data = ...;
Tensor tensor = Tensor.build("name", "bcyx", data);
```

Note that it is also necessary to generate the agnostic tensors that correspond to the output of the model.

These tensors are going to host the results of the inference.

Output tensors can be created as empty tensors and only contain the name and axes order of the output tensor:

```java
// Without allocation of memory
Tensor.buildEmptyTensor("outputName", "bcyx");
// Allocating memory
Tensor<FloatType> outTensor = Tensor.buildEmptyTensorAndAllocateMemory("output0",
                                                                       "bcyx",
                                                                       new long[] {1, 2, 512, 512},
                                                                       new FloatType());
```

Or can be constructed with an ImgLib2 object with the expected shape and data type of the output to allocate memory prior to execution.

```java
RandomAccessibleInterval<FloatType> expectedData = ...;
Tensor output = Tensor.build("outputName", "bcyx", expectedData);
```

# Methods to build input tensors

Once the ImgLib2 `RandomAccessibleInterval` or the ImgLib2 `Img` or `ArrayImg` have been built by the main software

#### `Tensor.build( final String tensorName, final String axes, final RandomAccessibleInterval< T > data )`
Builds a JDLL tensor using the `tensorName` which is in some DL frameworks used to identify the tensor in the model, the `axes` which are useful to convert the JDLL tensor into the corresponding DL framework tensor and the data stored in the `data` argument.
* `tensorName`: name of the tensor as given in the model (among the [currently supported DL frameworks](https://github.com/bioimage-io/JDLL/wiki/Engine-Management#supported-deep-learning--frameworks) it is only important for Tensorflow).
* `axes`: String representing the order of the dimensions (axes) of the tensor. For example `axes = "bcyx"` means that the tensor has for dimensions. The first one, `b` is `batch_size`, `c` means `channels`, `y` means `height` and `x` is `width`. For more info about the axes click [here](https://github.com/bioimage-io/spec-bioimage-io/blob/gh-pages/model_spec_latest.md) and look for the word `axes`. 
* `data`: data of the tensor as an ImgLib2 `Img`, `ArrayImg`, `RandomAccessibleInterval` or similar.

# Methods to build output tensors