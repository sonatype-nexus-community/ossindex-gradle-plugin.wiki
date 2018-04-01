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
1. Ignore package
2. Ignore specific vulnerability
3. Ignore vulnerability:version
4. Ignore package:vulnerability
5. Ignore package:vulnerability:version

Notes/Suggestions From Related Issues
=====================================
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