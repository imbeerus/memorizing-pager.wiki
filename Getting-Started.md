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
	compile 'com.github.kekc42:memorizing-pager:{latest-version}'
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
For MemorizingPager view do it as you always do.
```
MemorizingPager viewPager =  (MemorizingPager) findViewById(R.id.vp_content);
``` 
Don't forget to override getCount() in your FragmentPagerAdapter with the same count like numPages property
```
@Override
  public int getCount() {
    return NUM_PAGES;
  }
```
For disabling BottomNavigationView shift mode use the helper class like below.
```
BottomNavigationView bottomNavigationView = (BottomNavigationView) findViewById(R.id.navigation_bar);
BottomNavigationViewHelper.disableShiftMode(bottomNavigationView);
``` 
You'll need to execute this method each time you change menu items in your BottomNavigationView.
## Setting up listeners
You can implement listeners in your MainActivity like in [demo app](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivity.java).

### Activity.onBackPressed
```
 @Override
  public void onBackPressed() {
    if (!viewPager.isNavigationHistoryEmpty()) {
      viewPager.setCurrentItem(viewPager.removeLastSelectedItem(), false);
    } else if (mViewPager.getCurrentItem() != 0) {
      viewPager.setCurrentItem(0, false);
    } else {
      super.onBackPressed();
    }
  }
```
### BottomNavigationView.OnNavigationItemSelectedListener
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

We can do it because of we [setup menu](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/res/menu/navigation.xml) items property `android:orderInCategory` with values from 0 to numPages (0, 1, 2 in this case).

### ViewPager.OnPageChangeListener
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
## onSaveInstanceState
The State of MemorizingPager saved automatically only when you give it an id in xml or call setId.

Otherwise, you have to call View#onSaveInstanceState and write the Parcelable returned to the parcel you get in Activity#onSaveInstanceState to save the state and subsequently read it and pass it to View#onRestoreInstanceState from Activity#onRestoreInstanceState.