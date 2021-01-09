# Dependency Management #

* Read [https://docs.gradle.org/current/userguide/introduction_dependency_management.html](https://docs.gradle.org/current/userguide/introduction_dependency_management.html) for an introduction to the subject.

* Look into the example in [build.gradle](https://github.com/isel-leic-ls/1819-1-common/blob/master/build.gradle), namely

The dependency repository definition
```
repositories {
    mavenCentral()
}
```

The dependencies definition
```
dependencies {
    compile group: 'org.postgresql', name: 'postgresql', version: '42.+'
    compile group: 'org.eclipse.jetty', name: 'jetty-servlet', version: '9.4.12.v20180830'
    compile group: 'org.slf4j', name: 'slf4j-api', version: '1.+'
    runtime group: 'org.slf4j', name: 'slf4j-simple', version: '1.+'
    testCompile group: 'junit', name: 'junit', version: '4.+'
}

```

* Run `./gradlew dependencies` to observe the dependency graph.


