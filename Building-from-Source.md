Details the steps necessary to download the Protege Desktop source code, and build a distribution from those sources.

To follow this step-by-step guide, you must have [Maven](http://maven.apache.org/) and [Git](http://git-scm.com/) installed.

* Get a copy of the Protege Desktop source code by typing in a console:

```
git clone [https://github.com/protegeproject/protege.git](https://github.com/protegeproject/protege.git) protege
```

* Change into the protege directory.
* Type `mvn clean package`.

After the build completes, a Protege Desktop distribution will be available in the following directory:

`protege/protege-distribution/target/protege-${version}-platform-independent-bin/Protege-${version}`

for example

`protege-distribution/target/protege-5.0.0-beta-18-SNAPSHOT-platform-independent/Protege-5.0.0-beta-18-SNAPSHOT`

Use the run.bat or run.sh scripts to launch Protege Desktop.