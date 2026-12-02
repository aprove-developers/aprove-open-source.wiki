Let `$APROVE` be the location of your clone of the [aprove-open-source repository](https://github.com/aprove-developers/aprove-open-source) (see [Setting up the Environment](./Setting-up-the-Environment "wikilink")).
There are two different views of the project:

## Standalone

This is independent of any IDE. You need a JDK 25 and [Apache Ant](https://ant.apache.org/).

### Configuration Files

* `$APROVE/build-aprove.xml`

### Steps

1. `cd $APROVE`
2. `ant -f build-aprove.xml dist`

### Result

* `$APROVE/dist/lib/aprove.jar`

See [Ant build file](./Ant-build-file "wikilink") for the other available targets and for what `dist` does in detail.

## Eclipse Development

This describes the view of your Eclipse IDE on the project. Thus, it is not really a build and has no steps. Eclipse compiles the project into `$APROVE/buildEcl/`.
How to import the project into Eclipse is described in [Setting up the Environment](./Setting-up-the-Environment "wikilink").

### Configuration Files

* `$APROVE/.project`
* `$APROVE/.classpath`
* `$APROVE/.settings/org.eclipse.jdt.core.prefs`
