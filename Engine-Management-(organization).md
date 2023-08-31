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

The method returns all the engines installed, even if they are not supported by the operating system or the Java version. To return only the engines installed completely compatible use [`InstalledEngines.getDownloadedForOS(String enginesPath)`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-(organization)#listdeeplearningversion-installedenginesgetdownloadedforosstring-enginespath).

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




#### `List<DeepLearningVersion> InstalledEngines.getDownloadedForOS(String enginesPath)`
Method that returns a list of all the DL engines installed on the wanted directory for the OS and Java version used. The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.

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




#### `List<DeepLearningVersion> InstalledEngines.getDownloadedForFramework(String enginesPath, String framework)`
Method that returns a list of all the DL engines installed on the wanted directory for a specific DL framework. The output is a `List` of instances of [`DeepLearningVersion`](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-Extra-(DeepLearningVersion)) from which the wanted information about the engine can be obtained.

* enginesPath: directory where the engines are installed.
* framework: DL framework for which the engines want to be retrieved

Below there is an example using the method. The engine installation for the example is the one depicted in the image above:

```
String enginesPath = "C:\\Users\\carlos\icy\\engines";
String framework = "tensorflow";
List<DeepLearningVersions> installedVersions = InstalledEngines.getDownloadedForFramework(enginesPath, framework);

System.out.println(installedVersions.get(0).getFramework());
System.out.println(installedVersions.get(0).getVersion());
```

Output:
```
tensorflow
1.12.0
```

#### `List<String> InstalledEngines.getDownloadedPythonVersionsForFramework(String enginesPath, String framework)`
Method that returns a list of the versions installed for the engine of teh corresponding framework. The output is a `List` of `String`.

* enginesPath: directory where the engines are installed.
* framework: DL framework for which the engines want to be retrieved

Below there is an example using the method. The engine installation for the example is the one depicted in the image above:

```
String enginesPath = "C:\\Users\\carlos\icy\\engines";
String framework = "tensorflow";
List<String> installedVersions = InstalledEngines.getDownloadedPythonVersionsForFramework(enginesPath, framework);

System.out.println(installedVersions);
```

Output:
```
[1.12.0, 1.15.0]
```

#### `boolean InstalledEngines.checkFrameworkVersionInstalled(String framework, String version, String enginesDir)`
Method that searches if a DL engine from the wanted DL framework and version has been installed or not and returns `true` if it has or `false` otherwise.

* framework: DL framework of interest
* version: version of the DL framework of interest
* enginesDir: directory where the engines are installed.

Below there is an example using the method. The engine installation for the example is the one depicted in the image above:

```
String enginesPath = "C:\\Users\\carlos\icy\\engines";
String framework = "tensorflow";
String version = "1.15.0";
boolean installed = InstalledEngines.checkFrameworkVersionInstalled(framework, version, enginesPath);

String notInstalledVersion = "2.0.0";
boolean notInstalled = InstalledEngines.checkFrameworkVersionInstalled(framework, notInstalledVersion, enginesPath);

System.out.println(installed);
System.out.println(notInstalled);
```

Output:
```
true
false
```


#### `List<DeepLearningVersion> InstalledEngines.checkEngineWithArgsInstalled(String framework, String version, Boolean cpu, Boolean gpu, Boolean rosetta, Integer minJavaVersion, String enginesDir)`

Method to find and engine among the ones installed by setting the wanted parameters.

* framework: name of the DL framework, if `null` it will look for any DL framework
* version: version of the DL framework of interest, if `null` it will look for any version
* cpu: whether it supports CPU or not, if `null` it will look for both
* gpu: whether it supports GPU or not, if `null` it will look for both
* rosetta: special parameter for ARM64 chips........FILL HEREEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEe
