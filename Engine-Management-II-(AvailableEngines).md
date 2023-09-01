# Introduction

When JDLL is first installed it is "empty", to be able to run models, the corresponding Deep Learning (DL) frameworks (engines) are need to be downloaded and setup ([explained here](https://github.com/bioimage-io/JDLL/wiki/Engine-Installation-(EngineManagement))).

Each model might need a different DL framework and version, thus for several models the user might end up with many new engines installed. JDLL offers tools to keep track of what is available and what has been installed to minimize conflicts and improve user experience.

These tools are separted in two classes, one helps understanding which engines have already been installed: `io.bioimage.modelrunner.versionmanagement.InstalledEngines` and the other one provides information about the engines that can be installed: `io.bioimage.modelrunner.versionmanagement.AvailableEngines`.

In this page the class `io.bioimage.modelrunner.versionmanagement.AvailableEngines` and its methods are going to be detailed to help users understand how they can retrieve the information about the engines that can be installed and used from JDLL.

# `io.bioimage.modelrunner.versionmanagement.AvailableEngines`

## General description

The class comprises various methods for obtaining information about engines compatible with JDLL, which, in turn, aids in improving engine management. 

All the information about the engines supported by JDLL can be found in the [engines JSON file](https://github.com/bioimage-io/JDLL/blob/main/src/main/resources/availableDLVersions.json). This file enumerates all the engines available in JDLL together with the name of their DL framework, the version number in Python, the version number in Java, the operating system that supports it, the minimum Java version required to use it, whether it supports GPU or not, whether it supports CPU or not, whether it supports [Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) or not and all the JAR files that are needed to run the engine.

The information of each of the engines can be instantiated as a `DeepLearningVersion` object to easily access each of its fields. This is better described in the JDLL Wiki page [Engine Management I (DeepLearningVersion)](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-I-(DeepLearningVersion)).


## Constructor
The `AvailableEngines` object can be instantiated by reading the [engines JSON file](https://github.com/bioimage-io/JDLL/blob/main/src/main/resources/availableDLVersions.json). The follwwing code snippet creates an `AvailableEngines` instance:
```
BufferedReader br = new BufferedReader(new InputStreamReader(
                AvailableEngines.class.getClassLoader().getResourceAsStream("availableDLVersions.json")));
Gson g = new Gson();
AvailableEngines availableEngines = g.fromJson(br, AvailableEngines.class);
```

All the versions present in the JSON file can be retrieved by:
```
availableEngines.getVersions();
```

The two snippets of code above together is exactly what the method [`AvailableEngines.getAll()`]() does. Note that the code above is relatively low level compared to the simple method call `AvailableEngines.getAll()`. It is easier to use the static methods that are going to be detailed below for simple tasks. However, it is always useful to understand how the low level object works in case the user wants to implement a more complex logic.


## Static methos

#### `AvailableEngines AvailableEngines.getAll()`