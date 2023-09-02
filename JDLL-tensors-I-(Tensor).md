# Introduction

Tensors are one of the key components of Deep Learning, the network weights are tensors and the inputs an outputs are tensors. Thus a good, intuitive tensor API is crucial for any Deep Learning (DL) library. Each DL framework has their own tensor representation and even though some efforts are being made towards cross-compatibility ([example 1](https://keras.io/keras_core/), [example 2](http://djl.ai/)), they are pretty much incompatible between each other.

JDLL aims to provide a common DL Java API to be able to use any framework in a unified way, without introducing extra complexity to the developer. Being such an important part, tensor management and creation for inputs and ouputs for inference is required to be unique and intuititve too. **Regard that JDLL currently only supports inference and does not allow DL network development, thus the only tensors that can be created are those representing inputs or outputs**.


JDLL tensors are created by the end developer and then JDLL converts them into tensors of the specific DL framework (engine) to be able to make inference on them by the DL model. After the model is run, the engine-specific tensors are converted into general JDLL tensors. The JDLL output tensors are the one the user "receives" after running the model. 

JDLL tensors are based on ImgLib2 images. The ImgLib2 images are the ones that actually contain the ordered data of the tensor. JDLL tensors are just a wrapper arround them providing useful methods that make that ImgLib2 images usable by Deep LEarning frameworks.

ImgLib2 was chosen after trying many other frameworks. The reason is because it is fast, efficient, has a great community support, is coded entirely in Java, and employs referencing rather than copying when possible, thus saving memory by avoiding duplication. 

Tensor management is controlled by one class in JDLL: `io.bioimage.modelrunner.tensor.Tensor`. This class and its methods are going to be detailed in this Wiki page.

# `io.bioimage.modelrunner.tensor.Tensor`

## General description
This class provides the methods to create, close and manage JDLL tensors.

JDLL tensors are based in ImgLib2 images and have 3 key parts:

- Tensor name. The name given to each tensor. It has to be unique. It is important for Tensorflow tensors, because it is used to identify the inputs and ouputs of the model, but not important for Onnx or Pytorch.

- Tensor axes order. The order of the dimensions of the tensor. The possible dimensions are: `batch` or `b`, `depth` or `z`, `witdh` or `x`, `height` or `y` and `channels` or `c`. One possible tensor axes order for a 4D tensor is `bcyx`. This parameter is equivalent to the one described in the Bioimage.io rdf.yaml file, find another explanation for it [here](https://github.com/bioimage-io/spec-bioimage-io/blob/gh-pages/model_spec_latest.md).

- Tensor data. The actual numeric values of each of the positions of the tensor. This information is stored as an ImgLib2 image.