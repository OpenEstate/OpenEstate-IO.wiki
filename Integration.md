Integration
===========

The following page describes how to integrate *OpenEstate-IO* into your Java
application. If you're using [Maven](http://maven.apache.org/), please follow
the advices for [[Integration with Maven]].


Download release package
------------------------

With each [release](https://github.com/OpenEstate/OpenEstate-IO/releases)
we're providing a package, that contains all necessary files to work with
*OpenEstate-IO*.

After you've extracted the release package, you can find the following files and
folders:

-   `lib` folder contains compiled code, sources and javadocs of the
    *OpenEstate-IO* libraries

-   `lib/3rdparty` folder contains compiled code, sources and javadocs of the
    dependencies

-   `javadoc` folder contains the complete API documentation of *OpenEstate-IO*

-   `docs` folder contains documentations from the
    [project wiki](https://github.com/OpenEstate/OpenEstate-IO/wiki)

-   `specs` folder contains specifications of the implemented formats

-   `CONTRIBUTING.md` contains notes about how to contribute to this project

-   `LICENSE.txt` contains the license text

-   `README.md` contains the project readme

-   `README-*.md` contains the readme of specific sub projects

-   `TERMS-OPENIMMO.md` contains a copy of the
    [terms of use by OpenImmo e.V.](http://openimmo.de/go.php/p/24/download.htm)


Add dependencies to your application
------------------------------------

You need to add `lib/OpenEstate-IO-Core-1.0-SNAPSHOT.jar`, the library of the
format you want to implement and the libraries from `lib/3rdparty/*.jar` to the
dependencies of your application.


Happy coding
------------

From now on you can use *OpenEstate-IO* within your application. Have a look at
the [[usage page|Usage-in-General]] for some example code.
