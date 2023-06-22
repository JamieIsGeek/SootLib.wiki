# Installation

SootLib is a standalone repo that doesn't require any additional plugins on your Minecraft server, simply compile it with your plugin.

## Maven
To integrate this with a maven project, you must first add the JitPack repository to your pom.xml file:
```xml
<repositories>
	<repository>
        	<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```

Once you have done this you can then add the dependancy to your project.
```xml
<dependency>
    <groupId>com.github.JamieIsGeek</groupId>
    <artifactId>SootLib</artifactId>
    <version>RELEASE</version>
</dependency>
```

### Make sure to replace `RELEASE` with the latest GitHub release tag, it can either be found on the README.md or on https://jitpack.io/#JamieIsGeek/SootLib/


## Gradle
To integrate this with a gradle project you gotta add the JitPack repo to your build.gradle
```
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
	}
}
```

Once you have done that you can then add the dependancy to your build.gradle:
```
dependencies {
    compileOnly 'com.github.JamieIsGeek:SootLib:RELEASE'
}
```

# Reminder
Make sure to replace `RELEASE` with the latest GitHub release tag, it can either be found on the README.md or on https://jitpack.io/#JamieIsGeek/SootLib/. This needs to be done for both Maven and Gradle.