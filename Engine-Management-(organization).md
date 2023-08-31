# Introduction

When JDLL is first installed it is "empty", to be able to run models, the corresponding Deep Learning (DL) frameworks (engines) are need to be downloaded and setup ([explained here](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-(installation))).

Each model might need a different DL framework and version, thus for several models the user might end up with many new engines installed. JDLL offers tools to keep track of what is available and what has been installed to minimize conflicts and improve user experience.

These tools are separted in two classes, one helps understanding which engines have already been installed: `io.bioimage.modelrunner.versionmanagement.InstalledEngines` and the other one provides information about the engines that can be installed: `io.bioimage.modelrunner.versionmanagement.AvailableEngines`.

# `io.bioimage.modelrunner.versionmanagement.InstalledEngines`

## General description

Class that contains a collection of methods to get information about the already installed engines.

![alt text](https://raw.githubusercontent.com/bioimage-io/model-runner-java/main/wiki/engines_folders.png)

*Example of locally installed engines*

#### `List<DeepLearningVersion> InstalledEngines.getAll(String enginesPath)`
Method that returns a list of all the DL engines installed on the wanted directory. The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.

* enginesPath: directory where the engines are installed.

Below there is an example using the method. The engine installation for the example is the one depicted in the image above:

```
String enginesPath = "C:\\Users\\carlos\icy\\engines";
List<DeepLearningVersions> installedVersions = InstalledEngines.getAll(enginesPath);

System.out.println(installedVersions.get(0).getFramework());
System.out.println(installedVersions.get(0).getVersion());
```

Output:
```
pytorch
1.4.0
```