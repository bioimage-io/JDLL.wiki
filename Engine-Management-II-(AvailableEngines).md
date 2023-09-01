# Introduction

When JDLL is first installed it is "empty", to be able to run models, the corresponding Deep Learning (DL) frameworks (engines) are need to be downloaded and setup ([explained here](https://github.com/bioimage-io/JDLL/wiki/Engine-Installation-(EngineManagement))).

Each model might need a different DL framework and version, thus for several models the user might end up with many new engines installed. JDLL offers tools to keep track of what is available and what has been installed to minimize conflicts and improve user experience.

These tools are separted in two classes, one helps understanding which engines have already been installed: `io.bioimage.modelrunner.versionmanagement.InstalledEngines` and the other one provides information about the engines that can be installed: `io.bioimage.modelrunner.versionmanagement.AvailableEngines`.

In this page the class `io.bioimage.modelrunner.versionmanagement.AvailableEngines` and its methods are going to be detailed to help users understand how they can retrieve the information about the engines that can be installed and used from JDLL.

# `io.bioimage.modelrunner.versionmanagement.AvailableEngines`

## General description

Class that contains a collection of methods to get information about the already installed engines.