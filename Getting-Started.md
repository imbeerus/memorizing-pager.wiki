## Contents
* [Project setup](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#project-setup)
* [Adding layout](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#adding-layout)
* [Init](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#init)
* [Setting up listeners](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#setting-up-listeners)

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

### XML
``` 
<com.coloredpanda.memorizingpager.MemorizingPager
    android:id="@+id/vp_content"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1"
    app:numPages="3" />
```
#### Properties:
* `app:numPages`    (integer)       
## Init
## Setting up listeners