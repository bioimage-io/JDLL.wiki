# Currently supported frameworks

Currently JDLL supports 3 Deep Learning frameworks:

- [Tensorflow 1 and 2](https://www.tensorflow.org/). The tags used to refer to this framework are `tensorflow` or `tensorflow_saved_model_bundled` (second one is the one used by [Bioimage.io](https://bioimage.io/#/)).

- [Pytorch 1 and 2](https://pytorch.org/). The tags used to refer to this framework are `pytorch` or `torchscript` (second one is the one used by [Bioimage.io](https://bioimage.io/#/)).

- [Onnx](https://onnx.ai/). The tag used to refer to this framework is `onnx`.


| DL framework | Tag in JDLL | Versions for Windows-x86_64 | Versions for Linux-x86_64 | Versions for MacOS-x86_64 | Versions for Linux-arm64 | Versions for MacOS-arm64 |
|--------------|-------------|-----------------------------|---------------------------|---------------------------|--------------------------|-------------------------|
|Tensorfow| `tensorflow` or `tensorflow_saved_model_bundle` | 1.12.0, 1.13.1, 1.14.0, 1.15.0, 2.3.1, 2.4.1, 2.7.0, 2.7.1, 2.7.4, 2.10.1 | 1.12.0, 1.13.1, 1.14.0, 1.15.0, 2.3.1, 2.4.1, 2.7.0, 2.7.1, 2.7.4, 2.10.1 | 1.12.0, 1.13.1, 1.14.0, 1.15.0, 2.3.1, 2.4.1, 2.7.0, 2.7.1, 2.7.4, 2.10.1 | 2.7.0 | 2.7.0 |
|Pytorch| `pytorch` or `torchscript` | 1.7.1, 1.8.1, 1.9.0, 1.9.1, 1.10.0, 1.11.0, 1.12.1, 1.13.0, 1.13.1, 2.0.0 | 1.7.1, 1.8.1, 1.9.0, 1.9.1, 1.10.0, 1.11.0, 1.12.1, 1.13.0, 1.13.1, 2.0.0 | 1.7.1, 1.8.1, 1.9.0, 1.9.1, 1.10.0, 1.11.0, 1.12.1, 1.13.0, 1.13.1, 2.0.0 | 1.11.0, 1.12.1, 1.13.0, 1.13.1, 2.0.0 | 1.11.0, 1.12.1, 1.13.0, 1.13.1, 2.0.0 |
|Onnx*| `onnx` | 8(1.3.1), 9(1.4.0), 10(1.5.2), 11(1.6.0), 12(1.7.0), 13(1.8.1), 14(1.9.0), 15(1.10.0), 16(1.11.0), 17(1.12.1), 18(1.13.1) | 8(1.3.1), 9(1.4.0), 10(1.5.2), 11(1.6.0), 12(1.7.0), 13(1.8.1), 14(1.9.0), 15(1.10.0), 16(1.11.0), 17(1.12.1), 18(1.13.1) | 8(1.3.1), 9(1.4.0), 10(1.5.2), 11(1.6.0), 12(1.7.0), 13(1.8.1), 14(1.9.0), 15(1.10.0), 16(1.11.0), 17(1.12.1), 18(1.13.1) |  17(1.12.1), 18(1.13.1) |  17(1.12.1), 18(1.13.1) |

**For the versions column in Onnx, the number not in parenthesis refers to the opset version (used in the Bioimage.io rdf.yaml) and the number in parenthesis represents the actual version.*


MacOS systems do not support GPU acceleration, although arm64 chips in newer Macs accelerate greatly the computation. On the other hand, for Windows and Linux-x86_64, for every DL framework and version there is an engine that supports GPU.
