# JNA version incompatibility

One of the most common problems when trying to run **Pytorch** models with JDLL is due to the JNA library. 

The [JNA library](https://github.com/java-native-access/jna) enables the access to native code from Java. Torchscript accesses Pytorch native code using this library. Due to the custom classloading approach, if a version of **JNA JAR** lower than (<5) is already loaded in the classloader that is used as the parent of the new engine classloader the load of teh model will fail. The Pytorch engine comes with the latest JAR version available of JNA, the [5.13.0](https://mvnrepository.com/artifact/net.java.dev.jna/jna) one. If this error happens to you, please consider updating the main software JNA version.

If it is completely impossible to update your JNA version, there is one trick that could work as a workaround. Copy the JAR file for the JNA version you are using to the Pytorch engine folder, delete the JNA 5.13.0 version JAR and rename your old JNA version JAR to the new version.

If your JAR was `jna-4.5.1.jar`, rename it to `jna-5.13.0.jar`.

# Arm64, MacOS M, Rosetta

# Compatible versions

# Loading two engine versions in the same session

# Possible problems creating and loading a model

## Needed engine is missing

## Classloading problem

