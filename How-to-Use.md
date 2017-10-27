This will guide you through how to add AppIntro to your project and get set up.

### Add the JitPack repository to your build file
###### Add it in your root build.gradle at the end of repositories:
```gradle
allprojects {
    repositories {
	...
	maven { url 'https://jitpack.io' }
    }
}
```

### Add Gradle dependency
```gradle
dependencies {
    compile 'com.github.apl-devs:appintro:v4.2.2'
}
```

## Set up Activity
AppIntro offers two types of Intros for you to use.

| Layout 1        | Layout 2           |
| :-------------: | :-------------: |
|<img src="https://github.com/PaoloRotolo/AppIntro/blob/master/art/intro.png" width="300">|<img src="https://github.com/PaoloRotolo/AppIntro/blob/master/art/layout2.png" width="300">|

To use these layouts, simply create a new Activity that overrides AppIntro or AppIntro2. Here's code for each.

Layout 1:

```java
public class MyIntro extends AppIntro {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Add your slide's fragments here
        // AppIntro will automatically generate the dots indicator and buttons.
        addSlide(first_fragment);
        addSlide(second_fragment);
        addSlide(third_fragment);
        addSlide(fourth_fragment);

        // Instead of fragments, you can also use our default slide
        // Just set a title, description, background and image. AppIntro will do the rest
        addSlide(AppIntroFragment.newInstance(title, description, image, background_colour));

        // OPTIONAL METHODS

        // Override bar/separator color
        setBarColor(Color.parseColor("#3F51B5"));
        setSeparatorColor(Color.parseColor("#2196F3"));

        // SHOW or HIDE the statusbar
        showStatusBar(true);

        // Edit the color of the nav bar on Lollipop+ devices
        setNavBarColor(Color.parseColor("#3F51B5"));

        // Hide Skip/Done button
        showSkipButton(false);
        showDoneButton(false);

        // Turn vibration on and set intensity
        // NOTE: you will probably need to ask VIBRATE permisssion in Manifest
        setVibrate(true);
        setVibrateIntensity(30);

        // Animations -- use only one of the below. Using both could cause errors.
        setFadeAnimation(); // OR
        setZoomAnimation(); // OR
        setFlowAnimation(); // OR
        setSlideOverAnimation(); // OR
        setDepthAnimation(); // OR
        setCustomTransformer(yourCustomTransformer);

        // Permissions -- takes a permission and slide number
        askForPermissions(new String[]{Manifest.permission.CAMERA}, 3);
    }

    @Override
    public void onSkipPressed() {
      // Do something when users tap on Skip button.
    }

    @Override
    public void onNextPressed() {
      // Do something when users tap on Next button.
    }

    @Override
    public void onDonePressed() {
      // Do something when users tap on Done button.
      finish();
    }

    @Override
    public void onSlideChanged() {
      // Do something when slide is changed
    }
}
```

Layout 2:

```java
public class MyIntro extends AppIntro2 {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Add your slide's fragments here
        // AppIntro will automatically generate the dots indicator and buttons.
        addSlide(first_fragment);
        addSlide(second_fragment);
        addSlide(third_fragment);
        addSlide(fourth_fragment);

        // Instead of fragments, you can also use our default slide
        // Just set a title, description, background and image. AppIntro will do the rest
        addSlide(AppIntroFragment.newInstance(title, description, image, background_colour));

        // OPTIONAL METHODS

        // SHOW or HIDE the statusbar
        showStatusBar(true);

        // Edit the color of the nav bar on Lollipop+ devices
        setNavBarColor(Color.parseColor("#3F51B5"))

        // Turn vibration on and set intensity
        // NOTE: you will need to ask VIBRATE permission in Manifest if you haven't already
        setVibrate(true);
        setVibrateIntensity(30);

        // Animations -- use only one of the below. Using both could cause errors.
        setFadeAnimation(); // OR
        setZoomAnimation(); // OR
        setFlowAnimation(); // OR
        setSlideOverAnimation(); // OR
        setDepthAnimation(); // OR
        setCustomTransformer(yourCustomTransformer);

        // Permissions -- takes a permission and slide number
        askForPermissions(new String[]{Manifest.permission.CAMERA}, 3);
    }

    @Override
    public void onNextPressed() {
      // Do something when users tap on Next button.
    }

    @Override
    public void onDonePressed() {
      // Do something when users tap on Done button.
      finish();
    }

    @Override
    public void onSlideChanged() {
      // Do something when slide is changed
    }
}
```

## Add a Manifest Declaration
Finally, declare your intro as an activity and you're done!

``` xml
<activity android:name="com.example.example.intro"
    android:label="@string/app_intro" />
```

Do not declare the intro as your main app launcher unless you want the intro to launch every time your app starts. Down below is an example of how to launch the intro once from your main activity.

## Show the Intro Once
Below is an example of how to show the intro only once using SharedPreferences. The library doesn't come with support for this built in because it is up to the developer to handle how the intro is shown to users. This example launches from the MainActivity and a preference is stored to mark the activity as started before.

``` java
@Override
protected void onCreate(Bundle savedInstanceState) {

    ...

    //  Declare a new thread to do a preference check
    Thread t = new Thread(new Runnable() {
        @Override
        public void run() {
            //  Initialize SharedPreferences
            SharedPreferences getPrefs = PreferenceManager
                    .getDefaultSharedPreferences(getBaseContext());

            //  Create a new boolean and preference and set it to true
            boolean isFirstStart = getPrefs.getBoolean("firstStart", true);

            //  If the activity has never started before...
            if (isFirstStart) {

                //  Launch app intro
                final Intent i = new Intent(MainActivity.this, DefaultIntro.class);

                runOnUiThread(new Runnable() {
                  @Override public void run() {
                    startActivity(i);
                  }
                });

                //  Make a new preferences editor
                SharedPreferences.Editor e = getPrefs.edit();

                //  Edit preference to make it false because we don't want this to run again
                e.putBoolean("firstStart", false);

                //  Apply changes
                e.apply();
            }
        }
    });

    // Start the thread
    t.start();

    ...
}
```
**If the above method is unclear or you're not able to implement the same, then try writing the following code which uses [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences.html) in your MainActivity.java file**:-

`public static final String MyPrefs = "MyPrefs"; // Initialising a pref variable`
 
`/* In your onCreate method */`
`SharedPreferences sp = getSharedPreferences(MyPrefs, Context.MODE_PRIVATE);`
        `if (!sp.getBoolean("first", false)) {`
            `SharedPreferences.Editor editor = sp.edit();`
            `editor.putBoolean("first", true);`
            `editor.apply();`
            `Intent intent = new Intent(this, IntroActivity.class); // Call the AppIntro java class`
            `startActivity(intent);`
        `}`