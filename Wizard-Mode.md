This is a new feature that has been requested by some developers to use AppIntro library to create setup wizards. By default the AppIntro layouts are initiated in Intro mode. To enable Wizard mode, we need to declare separately to enable wizard mode.
In Wizard mode, you can freely navigate between the slides using bottom bar navigation, without losing the states of slide fragments. The Wizard mode is supported in both AppIntro & AppIntro2 layouts.

**Step 1**

First you need to set the library mode to Wizard mode.

```java
public class MyIntro extends AppIntro {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ...
        //To enable Wizard mode
        setWizardMode(true);
    }

    @Override
    public void onSkipPressed(Fragment currentFragment) {
        // Skip Logic. In case of Wizard Mode this callback denotes back button callback, inside the wizard ;-).
    }

    @Override
    public void onSlideChanged(@Nullable Fragment oldFragment, @Nullable Fragment newFragment) {
        // Replaces onNextPressed() and onSlideChanged()
    }

    @Override
    public void onDonePressed(Fragment currentFragment) {
        // Finish logic
    }
}
```

**Step 2**

Add your wizard slides using ```addSlide``` method


**Step 3**

That's it you are done!! Now the library will enable back/forward navigation in the activity layout. If you want to tweak the back button's visibility on last fragment, here is a way to do it. Declare this in onCreate method.

```java
setBackButtonVisibilityWithDone(true); //false to hide
```


PS :- If you are adding too many slides during the Wizard mode, there is a possibility that the app may crash due to memory overflow. So keep it brief & simple.
