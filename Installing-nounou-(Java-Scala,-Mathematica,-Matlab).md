# Prerequisite

Make sure that an up-to-date [Java Virtual Machine](https://www.java.com/) is available on your system. This will interpret, just-in-time compile, and run the code. Nounou is built for Java SE 7 (to allow use in older versions of Matlab and Mathematica), but run fine with 8.

You can confirm your Java version on your command prompt as follows:

	V:\docs\gh>java -version
	java version "1.8.0_05"
	Java(TM) SE Runtime Environment (build 1.8.0_05-b13)
	Java HotSpot(TM) 64-Bit Server VM (build 25.5-b02, mixed mode)



# Downloading nounou



1. **Recommended method for Java/Scala/MatLab:**

  - Use git to create a local clone of the central repository. </p>
  This will keep you up-to-date with the latest changes to the library, and will also let you contribute changes you make back into the library.
  The easiest way to get started with git may be to use the GitHub app for [Windows](https://windows.github.com/) or [Mac](https://mac.github.com/). Contributors may want to go for more advanced methods, such as using git from the command line, or using applications such as [tortoisegit](https://code.google.com/p/tortoisegit/wiki/SetupHowTo) 
  Git header information will also help you to keep track of which revision of the library you have used for each figure, etc.. This improves scientific reproducibility. </p>
      

1. **Alternative method for Java/Scala/MatLab:**

  - Download nounou.jar and library.jar to a directory of your choice, by right-clicking on the links [here](https://github.com/ktakagaki/nounou/tree/master/out/artifacts). 
 
1. **Recommended method for Mathematica:**

  - use the [nounouw](https://github.com/ktakagaki/nounouw) package, which also provides a graphic interface and many convenience functions for making nice plots.

  - the nounouw package includes the two above-mentioned *.jar files

1. If you are testing:

  - you will need the resource files, which include neurophysiological test data. This can be downloaded from either:
  
      - [bitbucket](https://bitbucket.org/ktakagaki/nounou-resources)
    
      - [private git repo](https://iwebdav.ifn-magdeburg.de/lingit/nounou-resources.git)

  - create a hard link to the resource folder within these repos under /src/test/resources (this folder is included in .gitignore):

			C:\prog\nounou\src\test>mklink /j resources c:\prog\nounou-resources\resources

			Verbindung erstellt für resources <<===>> c:\prog\nounou-resources\resources
   

# Getting Started
## With Java/Scala 

Just add nounou.jar and library.jar to your classpath. You can now use the functions. The current distribution targets Java SE 6. It will work without issues on 7 and the new Java SE 8.


## With Mathematica

The easiest way is to use the [nounouw](https://github.com/ktakagaki/nounouw) package, which also provides a graphic interface and many convenience functions for making nice plots.

In fact, this is the recommended way to use this package in general


## With MatLab

1. Clone git repository or download as described above.
2. Add the two *.jar files to the [MatLab Java classpath](http://www.mathworks.de/de/help/matlab/matlab_external/bringing-java-classes-and-methods-into-matlab-workspace.html). To do this for each session, do this:

		>> javaaddpath 'V:\docs\gh\nounou\out\artifacts'

where ...\artifacts would be the directory with your two *.jar files. 
 


