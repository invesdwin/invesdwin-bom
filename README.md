# invesdwin-bom

This project consists of a BOM-POM ([bill of materials](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)) that can be used to share dependency management between multiple projects. It contains the versions for often used dependencies in invesdwin.

## Maven

Releases and snapshots are deployed to this maven repository:
```
https://invesdwin.de/repo/invesdwin-oss-remote/
```

Dependency declaration:
```xml
<dependencyManagement>
	<dependencies>
		<dependency>
			<groupId>de.invesdwin</groupId>
			<artifactId>invesdwin-bom</artifactId>
			<version>1.0.17</version><!---project.version.invesdwin-bom-->
			<type>pom</type>
			<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
```

## Checkstyle gate

`build/pluginManagement` holds the single definition of `maven-checkstyle-plugin` (3.1.0, checkstyle 8.25,
`invesdwin-checkstyle-plugin` 1.0.4) and its multiline configuration. The root parents below this bom bind the
`check` goal at `process-test-classes` with a timestamped cache file and, where `invesdwin-maven-plugin` is
already bound, its `checkstyle-attest` goal at `test`; modules without Java sources pass. Normal lifecycle
builds that reach `process-test-classes` (`test`, `package`, `install`) therefore run the house ruleset without
a profile or a manual goal invocation. Parents resolve this bom from the repository through empty
`relativePath`, so install the edited bom before building any consumer.

## Support

If you need further assistance or have some ideas for improvements and don't want to create an issue here on github, feel free to start a discussion in our [invesdwin-platform](https://groups.google.com/forum/#!forum/invesdwin-platform) mailing list.
