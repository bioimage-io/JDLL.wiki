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

The two snippets of code above together is exactly what the method [`AvailableEngines.getAll()`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-II-(AvailableEngines)#availableengines-availableenginesgetall) does. Note that the code above is relatively low level compared to the simple method call `AvailableEngines.getAll()`. It is easier to use the static methods that are going to be detailed below. However, it is always useful to understand how the low level object works in case the user wants to implement a more complex logic.


## Static methos

#### `List<DeepLearningVersion> AvailableEngines.getAll()`

Method that returns a list of all the DL engines that are supported by JDLL. A particular engine can only exist for a single OS, thus if a DL framework version is supported by Windows, Linux and MacOS, the engine will be repeated 3 times, each of them having a different OS field.

The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.

To return only the engines compatible with the OS where the software is runnnig use [`AvailableEngines.getForCurrentOS()`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-II-(AvailableEngines)#listdeeplearningversion-availableenginesgetforcurrentos).

Below there is an example using the method. First all the engines are retrieved, then they are filtered for a specific version, framework and GPU compatibility. At the end, it can be seen how three engines for three different os are retrieved, while the actual DL engine is the same (Tensorflow 1.12.0 CPU).

```
List<DeepLearningVersion> allVersions = AvailableEngines.getAll();
List<DeepLearningVersion> versions = allVersions.stream.filter(v -> v.getFramework().equals("tensorflow") 
                                                                     & v.getVersion().equals("1.12.0")
                                                                     & v.getGPU() == false)
                                                        .collect(Collectors.toList());
for (DeepLearningVersion vv : versions)
   System.out.println(vv.getOS());
```

Output:
```
windows-x86_64
linux-x86_64
macosx-x86_64
```



#### `List<DeepLearningVersion> AvailableEngines.getForCurrentOS()`

Method that returns a list of all the DL engines that are supported by JDLL on the OS where the software is running. This method also filter the engines that are not compatible with the Java version of the JVM. In addition, in the case the computer is using [Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) the engines that do not support it are filtered too.

The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.


Below there is an example using the method. First all the engines are retrieved, then they are filtered for a specific version, framework and GPU compatibility. At the end, it can be seen that only one engine is returned and that the engine is for the current OS.

```
List<DeepLearningVersion> allVersions = AvailableEngines.getAll();
List<DeepLearningVersion> versions = allVersions.stream.filter(v -> v.getFramework().equals("tensorflow") 
                                                                     & v.getVersion().equals("1.12.0")
                                                                     & v.getGPU() == false)
                                                        .collect(Collectors.toList());
for (DeepLearningVersion vv : versions)
   System.out.println(vv.getOS());
```

Output:
```
windows-x86_64
```





#### `List<DeepLearningVersion> AvailableEngines.filterByFrameworkForOS(String framework)`

Method that returns a list of all the DL engines that are supported by JDLL on the OS where the software is running.

The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.

* framework: name of the DL framework of interest. The list of possible frameworks can be found [here]().


Below there is an example using the method. First all the engines are retrieved, then they are filtered for a specific version, framework and GPU compatibility. At the end, it can be seen that only one engine is returned and that the engine is for the current OS.

```
List<DeepLearningVersion> allVersions = AvailableEngines.getAll();
List<DeepLearningVersion> versions = allVersions.stream.filter(v -> v.getFramework().equals("tensorflow") 
                                                                     & v.getVersion().equals("1.12.0")
                                                                     & v.getGPU() == false)
                                                        .collect(Collectors.toList());
for (DeepLearningVersion vv : versions)
   System.out.println(vv.getOS());
```

Output:
```
windows-x86_64
```