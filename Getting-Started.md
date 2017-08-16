## Contents
* [Project setup](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#project-setup)
* [Adding layout](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#adding-layout)
* [Setting up listeners](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#setting-up-listeners)
* [onSaveInstanceState](https://github.com/kekc42/memorizing-pager/wiki/Getting-Started#onsaveinstancestate)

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
To begin, create a layout that contains a MemorizingPager and setup properties.
### XML:
``` 
<com.coloredpanda.memorizingpager.MemorizingPager
    android:id="@+id/vp_content"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1"
    app:numPages="3" />
```
### Properties:
* `app:numPages`    (integer) — Number of ViewPager fragments/BottomNavigationView menu items

### Init:
```
MemorizingPager viewPager =  (MemorizingPager) findViewById(R.id.vp_content);
NavigationManager navigationHistory = viewPager.getNavigationManager();
``` 
## Setting up listeners
You can implement listeners in your MainActivity like in [demo app](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivity.java#L13).

### [BottomNavigationView.OnNavigationItemSelectedListener](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivity.java#L81)
```
 @Override
  public boolean onNavigationItemSelected(@NonNull MenuItem item) {
    if (bottomNavigationView.getSelectedItemId() != item.getItemId()) {
      viewPager.setCurrentItem(item.getOrder());
      return true;
    } else {
      return false;
    }
  }
```
In this example for more clean code we use `item.getOrder()` instead of `item.getItemId()` with switch statement. 

We can do it because of we [setup menu](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/res/menu/navigation.xml) items property `android:orderInCategory` with values from 0 to numPages (0, 1, 2 in my case).

### [ViewPager.OnPageChangeListener](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivity.java#L94)
```
 @Override
  public void onPageSelected(int position) {
    bottomNavigationView.getMenu().getItem(position).setChecked(true);
  }

  @Override
  public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) {

  }

  @Override
  public void onPageScrollStateChanged(int state) {

  }
```
## [onSaveInstanceState](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivity.java#L42)
```
  @Override
  protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putParcelable("your_extra_key", navigationHistory);
  }

  private void restoreInstanceState(Bundle savedInstanceState) {
    navigationHistory = savedInstanceState.getParcelable("your_extra_key");
    if (navigationHistory != null && !navigationHistory.isEmpty()) {
      viewPager.setNavigationManager(navigationHistory);
      viewPager.setCurrentItem(navigationHistory.getLastSelectedItem(), false);
    } else {
      navigationHistory = viewPager.getNavigationManager();
    }
  }
```