This wiki contains developer documentation for the **Protege Desktop** application, versions 5.0 and above.

### Building from source
Details the steps necessary to download the Protege Desktop source code, and build a distribution from those sources.

To follow this step-by-step guide, you must have [Maven](http://maven.apache.org/) and [Git](http://git-scm.com/) installed.

* Checkout the Protege Desktop source code, i.e., "git clone [https://github.com/protegeproject/protege.git](https://github.com/protegeproject/protege.git) protege".
* Change into the protege directory.
* Type mvn clean install.

Once the build completes, a usable Protege Desktop installation will have been created in:

`protege/protege-distribution/target/protege-distribution-${version}-bin/Protege`

Use the run.bat or run.sh scripts to launch Protege Desktop.