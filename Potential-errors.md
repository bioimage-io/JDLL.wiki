# JNA version incompatibility

One of the most common problems when trying to run **Pytorch** models with JDLL is due to the JNA library. 

The [JNA library](https://github.com/java-native-access/jna) enables the access to native code from Java. Torchscript accesses Pytorch native code using this library. Due to the custom classloading approach, if a version of **JNA JAR** lower than (<5) is already loaded in the classloader that is used as the parent of the new engine classloader the load of teh model will fail. The Pytorch engine comes with the latest JAR version available of JNA, the [5.13.0](https://mvnrepository.com/artifact/net.java.dev.jna/jna) one. If this error happens to you, please consider updating the main software JNA version.

If it is completely impossible to update your JNA version, there is one trick that could work as a workaround. Copy the JAR file for the JNA version you are using to the Pytorch engine folder, delete the JNA 5.13.0 version JAR and rename your old JNA version JAR to the new version.

If your JAR was `jna-4.5.1.jar`, rename it to `jna-5.13.0.jar`.

# Arm64, MacOS M, Rosetta

The new Arm64 chips of Mac M1 and Mac M2 are bringing new computation possibilities and capabilities. But they are also producing many backwards compatibility problems.

In order to reduce the backwards compatibility issues [Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) was developed. Rosetta simulates a x86_64 chip to be able to use software not compatible with arm64 chips. Java 8, for example, si not compatible with arm64, but Rosetta does the trick to be able to run the majority of programs that exist in Java 8 in Mac M1 and Mac M2.

However, not all the software not compatible with arm64 can be run with Rosetta. In out case, Tensorflow 1 will not work for Arm64 based computers as the bindings do not exist for this chip and Rosetta is not able to load the x86_64 ones. And Tensorflow 2 will only work on those systems if used with the Arm64 bindings, because again, Rosetta is not able to load the Tensorflow 2 x86_64 native library.

This means that for example in ImageJ/Fiji, computers based on Arm64 chips (Mac M1 and M2) will not be able to use either Tensorflow 1 or Tensorflow 2 as ImageJ/Fiji still use Java 8.

This is not a JDLL issue, its an issue of incompatibility of the Tensorflow 1 and 2 libraries with Rosetta.

However, using Tensorflow 2 on a Java software that uses more modern Java versions, such as [Icy](https://icy.bioimageanalysis.org/) will work with the improved speed that Arm64 chips bring.

Tensorflow 1 Java at the moment remains incompatible with Arm64 chips.

# Compatible versions

# Loading two engine versions in the same session

# Possible problems creating and loading a model

## Needed engine is missing

## Classloading problem

