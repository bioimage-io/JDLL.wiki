Running a model in JDLL is intended to be simple and generic. The library deals internally with the different Deep Learning frameworks allowing the user to load and run every model in an uniform manner.

**Loading** refers to the action of bringing a DL model into computer memory to perform the predictions and **running the model/making inference** is the actual event of making the predictions. Both loading and running the model are time consuming tasks, however once a model has been loaded the model can be run without having to load it again until it is unloaded from memory or another model is loaded.

This page is going to provide a step by step guide on how to load a Deep Learning model from scratch. In order to get more information about running a model please click [here](https://github.com/bioimage-io/JDLL/wiki/Running-models).

# io.bioimage.modelrunner.model.Model

## General description

## Methods