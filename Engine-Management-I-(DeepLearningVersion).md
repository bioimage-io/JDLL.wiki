# Introduction
When JDLL is first installed it is "empty". To be able to run models, the corresponding Deep Learning (DL) frameworks (engines) have to be downloaded and setup ([explained here](https://github.com/bioimage-io/JDLL/wiki/Engine-Installation-(EngineManagement))).

Each model might need a different DL framework and version, thus for several models the user might end up with many new engines installed. JDLL offers tools to keep track of what is available and what has been installed to minimize conflicts and improve user experience.

These tools are separted in two classes, one helps understanding which engines have already been installed: `io.bioimage.modelrunner.versionmanagement.InstalledEngines` and the other one provides information about the engines that can be installed: `io.bioimage.modelrunner.versionmanagement.AvailableEngines`.

Each of the engines is characterized by several fields:

- Framework name. The name of the Deep Learning framework of the engine.
- Python version. The version of the DL framework in the Python API.
- Java version. The version of the DL framework in the Java API.
- OS. The operating system where then engine can be used.
- CPU. Whether the engine can be used in a CPU.
- GPU. Whether the engine can be used in a GPU.
- Minumum Java version. Minimum required Java version that the engine needs to work.
- [Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment). This field is only relevant for systems based on ARM64 chips. Rosetta is a translation process that allows users to run apps that contain x86_64 instructions on Apple silicon. Apple silicon and ARM64 chips are only supported after Java 11, older Java versions use Rosetta to be able to run. However, not all the softwares work well in ARM64, even with Rosetta. Thus, if `rosetta=true` the engine will be able to run on oler Java versions, and no if not. Again, this is only relevant for Apple silicon systems and a few Linux machines.
- JARs. List of JAR files that the engine needs to work.

In this page the class `io.bioimage.modelrunner.versionmanagement.AvailableEngines` and its methods are going to be detailed to help users understand how they can retrieve the information about the engines that can be installed and used from JDLL.

# `io.bioimage.modelrunner.versionmanagement.AvailableEngines`

## General description

The class comprises various methods for obtaining information about engines compatible with JDLL, which, in turn, aids in improving engine management. 

All the information about the engines supported by JDLL can be found in the [engines JSON file](https://github.com/bioimage-io/JDLL/blob/main/src/main/resources/availableDLVersions.json). This file enumerates all the engines available in JDLL together with the name of their DL framework, the version number in Python, the version number in Java, the operating system that supports it, the minimum Java version required to use it, whether it supports GPU or not, whether it supports CPU or not, whether it supports [Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) or not and all the JAR files that are needed to run the engine.

The information of each of the engines can be instantiated as a `DeepLearningVersion` object to easily access each of its fields. This is better described in the JDLL Wiki page [Engine Management I (DeepLearningVersion)](https://github.com/bioimage-io/JDLL/wiki/Engine-Management-I-(DeepLearningVersion)).