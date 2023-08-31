Running a model in JDLL is intended to be simple and generic. The library deals internally with the different Deep Learning frameworks allowing the user to load and run every model in an uniform manner.

**Loading** refers to the action of bringing a DL model into computer memory to perform the predictions and **running the model/making inference** is the actual event of making the predictions. Both loading and running the model are time consuming tasks, however once a model has been loaded the model can be run without having to load it again until it is unloaded from memory or another model is loaded.

This page is going to provides a step by step guide on how to load and run a Deep Learning model once the DL engine needed have already been defined in by an `EngineInfo` instance. Unless the model to be loaded is in the [Bioimage.io](https://bioimage.io/#/) format, every model requires an `EngineInfo` instance, so if loading the model of interest needs it and you are not familiar with it, please read first [the Wiki page dedicated to it](https://github.com/bioimage-io/JDLL/wiki/Load-and-run-models-I-(EngineInfo)). In order to get more information about running a model please click [here](https://github.com/bioimage-io/JDLL/wiki/Running-models).


# `io.bioimage.modelrunner.model.Model`

## General description
Once the engine to load the model has been defined by an `EngineInfo` instance the only missing step is to provide the loacation of the model.

## Static methods

#### `Model.createDeepLearningModel( String modelFolder, String modelSource, EngineInfo engineInfo )`

#### `Model.createBioimageioModelWithExactWeigths( String modelFolder, String modelSource, EngineInfo engineInfo )`

#### `Model.createDeepLearningModel( String modelFolder, String modelSource, EngineInfo engineInfo )`

#### `Model.createDeepLearningModel( String modelFolder, String modelSource, EngineInfo engineInfo )`

#### `Model.createDeepLearningModel( String modelFolder, String modelSource, EngineInfo engineInfo )`

