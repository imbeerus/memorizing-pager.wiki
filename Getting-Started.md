## Contents
* Project setup
* Adding layout 
* Setting up listeners

## Project setup
First, you have to import the memorizing-pager library to your Android project.

Add the JitPack repository to your **root** build.gradle at the end of repositories:
```
allprojects {
	repositories {
		...
		maven { url 'https://www.jitpack.io' }
	}
}
```
Then add the dependency to your **application-level** build.gradle
```
dependencies {
	compile 'com.github.kekc42:memorizing-pager:1.0.2'
}
```
## Adding layout 
## Setting up listeners