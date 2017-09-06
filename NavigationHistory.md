## Contents
* [Init](https://github.com/kekc42/memorizing-pager/wiki/NavigationHistory#init)
* [Setting up listeners](https://github.com/kekc42/memorizing-pager/wiki/NavigationHistory#setting-up-listeners)
* [Save and Restore state](https://github.com/kekc42/memorizing-pager/wiki/NavigationHistory#save-and-restore-state)

## Init:
```
NavigationHistory navigationHistory = new NavigationHistory();
``` 
For immediately transition of ViewPager paging use viewPager.setCurrentItem(item, smoothScroll) with false value. If you want to disable swiping in your ViewPager you can inherit MotionlessPager.
```
viewPager.setCurrentItem(item, false);
``` 
## Setting up listeners
You can implement listeners in your MainActivity like in [demo app](https://github.com/kekc42/memorizing-pager/blob/master/app/src/main/java/com/examples/memorizingpager_demo/MainActivityExtra.java).

### Activity.onBackPressed
```
 @Override
  public void onBackPressed() {
    if (!navigationHistory.isEmpty()) {
            viewPager.setCurrentItem(navigationHistory.popLastSelectedItem(), false);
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
            int itemId = item.getOrder();
            viewPager.setCurrentItem(itemId, false);
            navigationHistory.pushItem(itemId);
            return true;
        } else {
            return false;
        }
  }
```
## Save and Restore state

You can do something like this
### saveInstanceState
```
  @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putParcelable("your_key", navigationHistory);
    }
```
### restoreInstanceState
```
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ...
        NavigationHistory navigationHistory = savedInstanceState == null ? 
                        new NavigationHistory() : (NavigationHistory) savedInstanceState.getParcelable("your_key");
        ...
    }
```