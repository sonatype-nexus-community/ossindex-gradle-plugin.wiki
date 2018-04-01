There are a variety of situations and ways that vulnerabilities could be ignored. This document is an exploration of these ways and how we might implement the user-input side of things.

The actual filter library that will be written to implement the "ignore" functionality should be done in such a way that it can be shared with the ossindex-maven-plugin at the same time.

Related Issues
==============
https://github.com/OSSIndex/ossindex-gradle-plugin/issues/3
https://github.com/OSSIndex/ossindex-gradle-plugin/issues/7
https://github.com/OSSIndex/ossindex-gradle-plugin/issues/8
https://github.com/OSSIndex/ossindex-gradle-plugin/issues/10

Use Cases
=========
Exploring the ideas mentioned in the various related issues, it seems we have the following use cases. See "Appendix A" for supporting quotes from the issues.

Note that there are four main concepts with various permutations:

* Build Scope/Configuration (compile, testCompile, classpath, etc.)
* Artifact/Package, where the artifact may be the introducing package, or the vulnerable package itself
* Vulnerability (or in theory any package in between.) We don't need to specify both the introducing and vulnerable package when doing an ignore, because vulnerabilities are generally against a single package. This means you only really need to specify the introducing package as that is the one that provides the context in which we will be ignoring the vulnerability.
* Version which would be the version number of the "introducing" package for which we will ignore the vulnerability.

1. Ignore all vulnerabilities transitively included by a specific artifact
2. Ignore all vulnerabilities transitively included by a specific artifact version
3. Ignore specific vulnerability
4. Ignore specific vulnerability transitively included by a specific artifact
5. Ignore specific vulnerability transitively included by a specific artifact version
6. All of the above, but within the context of a specific scope/configuration (compile, testCompile, classpath, etc.)
7. Ignore all vulnerabilities in a specific build scope/configuration

Gradle Configuration
====================
The configuration for Gradle would have the following appearance:

```
T.B.D.
```

Appendix A: Notes/Suggestions From Related Issues
=================================================
From https://github.com/OSSIndex/ossindex-gradle-plugin/issues/10:

> You report on two types of package:
> 
> Introducing package
> Vulnerable package
> Within a project, users could have an introducing package that has been triaged as ok because the vulnerability isn't exposed by the way they are using the vulnerable package. For example, the vulnerability might be in an XML parser and they aren't using XML.
> 
> But later, some other developer could introduce the same vulnerability, in a different introducing package, and this time use they do use the XML parser, thereby exposing the vulnerability to malicious actors.
> 
> So in a perfect world it would be good if the ignore list could be expressed perhaps as an array of arrays like so:
> ```
> ignore = [
>     [
>         'introducing package name:version', 
>         'vulnerable package name:version', 
>         'vulnerability string'
>     ], 
>     ['etc', 'etc', 'etc']
> ]
> ```

From https://github.com/OSSIndex/ossindex-gradle-plugin/issues/8:

> The idea of this feature request is to merge and discuss the two feature requests which provide a way to ignore specific dependencies, artifacts, gradle configurations and CVEs (#3 #7).
>
> I think all these requests should be done at once to share a common way to define ignored stuff.
>
> My proposal would be to have as less methods as possible with different overloads (going from general => more specific):
>
> ignore (configuration, artifact, CVE)
>```
> audit {
>
>     // ignore a specific CVE in a specific artifact in a specific configuration
>     ignore 'compile' 'vulnerable-library' 'CVE1234'
>
>     // ignore all CVEs in a specific artifact in a specific configuration
>     ignore 'compile' 'vulnerable-library'
>     ignore 'testCompile' 'vulnerable-test-library'
>     ignore 'classpath' 'vulnerable-plugin'
>
>     // ignore all CVEs in a specific configuration
>     ignoreConfiguration 'classpath'
>
>     // ignore a specific CVE everywhere
>     ignoreCVE 'CVE1234'
>
>    // ignore a library/plugin in any configuration
>    ignoreArtifact 'vulnerable-artifact'
>
>    // only print warnings
>    failOnError = false // already implemented
>    failOnPluginErrors = false // don't break the build if a gradle plugin introduces vulnerabilities
> }
>```

...

> There already is a attribute named ignore which takes a list of artifacts (as stated in the docs):
> 
> ignore = [ 'org.dependency:thelibrary', 'net.awesomelibs:anotherlib:1.0.0' ]
> We shouldn't break it and also shouldn't introduce confusion by having attributes and methods with the same name but having different meanings (taking artifact, configuration, ...)

...

> It are not always cve issues
> would it make sense to take the ossindex id instead of cve?
> and have something like:
>
> ignore = [ 'org.dependency:thelibrary', '8402731131' ]


From https://github.com/OSSIndex/ossindex-gradle-plugin/issues/3:

> since I know that this plugin is only used to build a docker image I might not be concerned with the security issue, so I'd do something like this:
>
> audit {
>     failOnPluginErrors = false
> }
> or maybe "ignorePluginErrors" (but I like the idea of still printing the warnings but not failing the build)
