# Deep Learning frameworks (engines) organization

When JDLL is installed, none of the engines needed to run Deep Learning (DL) models are downloaded with it. There are more than 20 engines per Operating System (OS), thus in order to avoid dowloading an excesive amount of data, the user will decide which are the engines that they need.

JDLL allows the user to run any combination of engines in the same session, meaning that Tensorflow 1, Tensorflow 2, Pytorch or any other supported Java DL framework can be used one after another without needing to re-start the software. Models from different frameworks can now be combined in the same workflow.

This feat is achieved thanks to the a separate dynamic classloading system that loads each of the engine required JAR files in a separate classloader avoiding the conflicts that appear in the classspace with some of the DL frameworks. To enable the separate loading, each of the engines has to be downloaded in a separate folder, which is named following a naming convention that allows its identification. All the engine folders must be in the same directory.

The engine convention followed by each of the engine folders goes as follows:

`<DL_framework_name>-<python_version>-<java_api_version>-<os>-<architecture>-<cpu_if_it_runs_in_cpu>-<gpu_if_it_runs_in_gpu>`

Some names examples of existing engines are:

* `tensorflow-2.7.0-0.4.0-windows-x86_64-cpu-gpu`
* `pytorch-1.13.1-1.13.1-arm64-cpu`
* `tensorflow-1.15.0-1.15.0-linux-x86_64-cpu`
* `onnx-17-1.12.1-macosx-x86_64-cpu-gpu`

Below there is an example of how the directory where the engines are installed would look like. Also regard which are the contents of an engine folder:

![alt text](https://raw.githubusercontent.com/bioimage-io/model-runner-java/main/wiki/engines_folders.png)

A JDLL engine consists in the JAR files that are required to load the corresponding DL framework in Java. The JARs required per engine, version and OS are specified in [this json file](https://github.com/bioimage-io/model-runner-java/blob/main/src/main/resources/availableDLVersions.json)

# Installation of Deep Learning frameworks

As previously mentioned, JDLL is downloaded without engines, to start using DL models in Java the required engines need to be installed depending on the needs of the user.

The installation of engines can be done manually, creating the corresponding folders and downloading the specific [JARs] (https://github.com/bioimage-io/model-runner-java/blob/main/src/main/resources/availableDLVersions.json). However, as manually installing the engines is not optimal, JDLL enables the installation and management of engines with code.


## Methods to install an engine

The class `EngineManagement` from the package `io.bioimage.modelrunner.engine.installation` contains several static methods to install easily a Deep Learning framework and track its download.

#### `EngineManagement.installEngineWithArgsInDir(String framework, String version, boolean cpu, boolean gpu, String dir)`
Install an engine of interest providing the parameters that define it.
* `framework`: the DL framework of intererst (`pytorch`, `tensorflow`, `onnx`)
* `version`: the version of the DL framework we want to install (`2.7.0`, `1.3.0`,...). The supported versions correspond to the tag `pythonVersion` in [this file](https://github.com/bioimage-io/JDLL/blob/main/src/main/resources/availableDLVersions.json)
* `cpu`: whether the engine supports CPU or not
* `gpu`: whether the engine supports GPU or not
* `dir`; directory where the engine will be installed. The directory where the engine folder will be downloaded.

Regard that the method `EngineManagement.installEngineWithArgs(String framework, String version, boolean cpu, boolean gpu)` also exists. The only difference is that this method downloads the engine into a directory called `engines` inside the software directory.

If the engine specified does not exist or is not supported an exception will be thrown.

Regard that the method `EngineManagement.installEngineWithArgs(String framework, String version, boolean cpu, boolean gpu)` also exists. The only difference is that this method downloads the engine into a directory called `engines` inside the software directory.

#### `EngineManagement.installEngineInDir(DeepLearningVersion engine, String engineDir)`
Install an engine of interest providing the parameters that define it.
* `engine`: `DeepLearningVersion` object that defines a JDLL engine. The class `AvailableEngines` from the package `io.bioimage.modelrunner.versionmanagement` provides several methods that return lists of `DeepLearningVersion` objects filtered by framewoks or OS. For example the method `AvailableEngines.getAll()` reads the JSON file and returns a list containing all the engines supported by JDLL as `DeepLearningVersion` objects. The method 'AvailableEngines.getForCurrentOS()' returns the same but only considering the engines compatible with the OS where JDLL is running.
* `engineDir`; directory where the engine will be installed. The directory where the engine folder will be downloaded.

The Java class `DeepLearningVersion` is defined by JDLL. Another useful methods to get available engines as `DeepLearningVersion` objects is `AvailableEngines.getEngineForOsByParams(String framework, String version, boolean cpu, boolean gpu)`. This method retrieves the supported engines that fulfil the arguments. I any of the arguments is `null`, the parameter will not be taken into accout for filtering the engines.


### Installing engines for Bioimage.io models

JDLL is strongly is strongly integrated with the Bioimage.io. JDLL tries to simplify as much as possible running models from the Bioimage.io repository. This implies easying the installation of the required engine by the model.

There are several methods to install the DL frameworks needed by a Bioimage.io model directly:

#### `EngineManagement.installEnginesinDirForModelInFolder(String modelFolder, String enginesDir)`
Installs the engines supported by JDLL that are required by the Bioimage.io model, as specified in the `weights`field of the [rdf.yaml](https://github.com/bioimage-io/spec-bioimage-io/blob/gh-pages/model_spec_latest.md) file.

* `modelFolder`: folder of the Bioimage.io model. It is the parent directory of the rdf.yaml file
* `enginesDir`; directory where the engines will be installed

#### `EngineManagement.installEnginesForModelByNameinDir(String modelName, String enginesDir)`
Installs the engines supported by JDLL that are required by the Bioimage.io model, as specified in the `weights`field of the [rdf.yaml](https://github.com/bioimage-io/spec-bioimage-io/blob/gh-pages/model_spec_latest.md) file. The model is identified by its name (the field `name` in the rdf.yaml file).

* `modelName`: name of the model as defined in the field `name` of the rdf.yaml
* `enginesDir`; directory where the engines will be installed

#### `EngineManagement.installEnginesForModelByIDinDir(String modelID, String enginesDir)`
Installs the engines supported by JDLL that are required by the Bioimage.io model, as specified in the `weights`field of the [rdf.yaml](https://github.com/bioimage-io/spec-bioimage-io/blob/gh-pages/model_spec_latest.md) file. The model is identified by its name (the field `id` in the rdf.yaml file).

* `modelID`: model id of the model as defined in the field `id` of the rdf.yaml
* `enginesDir`; directory where the engines will be installed


JDLL OBJECTS CAN ALSO BE USED.


# Supported Deep Learning  frameworks

# Basic engine installation