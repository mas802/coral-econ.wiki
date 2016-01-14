# Requirements

The client machines need to be connected to a network that can establish a IP based socket connection to the server (usually they have to be in the same location/campus or the server needs to have a public IP address). The client also needs a suitable version of java installed (1.6 or later).

# Binaries (.jar files)

You need a copy of coral-dep.jar on the client as well as the platform version of the swt library.

# Starting the client.

To start the client you need to tell the entry point (```coral.CoralPolyp```) the server IP (```coral.host```) and port (```coral.port```) via command line options. 

It is also recommended to set the memory of the client with ```-Xmx512m -Xms128m```. If there are any ```OutOfMemoryException```s on the client, these are the values to increase.

## Windows (7 64bit)

Use the following command line either in the Terminal ```cmd.exe``` or in a ```.bat``` file. Note that the path separator for the -cp option is a semicolon here, while it is a colon on Unix based systems.

```
"java.exe" -Xmx512m -Xms128m -cp coral-dep.jar;swt-win32_x86_64.jar coral.CoralPolyp coral.host=192.168.1.1 coral.port=43802
```

## Mac OSX

Use the last line of the the following script directly in the Terminal or save the entire script as a  ```.command``` file and make it executable. Note that the path separator for the -cp option is a colon here, while it is a semicolon on Windows based systems.

On a Mac you first need to switch to the working directory. It is also necessary to tell java to start the X server.

```
#!/bin/bash          
cd `dirname $0`
java -XstartOnFirstThread -Xmx512m -Xms128m -cp coral-dep.jar:swt-osx.jar coral.CoralPolyp coral.host=192.168.1.1 coral.port=43802
```

## Linux

Use the last line of the the following script directly in the Terminal or save the entire script as a  ```.sh``` file and make it executable. Note that the path separator for the -cp option is a colon here, while it is a semicolon on Windows based systems.

```
#!/bin/bash          
java -Xmx512m -Xms128m -cp coral-dep.jar:swt-linux_x86_64.jar coral.CoralPolyp coral.host=192.168.1.1 coral.port=43802
```
