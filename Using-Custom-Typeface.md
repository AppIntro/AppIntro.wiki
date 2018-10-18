## Changing typefaces


If you want to use custom Typefaces then there is a very small modification you have to do. But first you need to understand how is it used.

**How is it implemented??**

Now we haven't added the ability to use
``Typeface`` object directly in our library because we have implemented our own classes to add Typefaces to prevent memory leaks due to Typeface objects. So in order to keep it safe, you just need to provide the font file's URL to assets folder in ``String`` format. That's it. We will handle the Typeface objects inside the library.

Assuming you are creating slides using ```AppIntroFragment.newInstance```, here is the change you need to do.

Before
```java
AppIntroFragment.newInstance(title, description, image, background_colour);
```

After
```java
AppIntroFragment.newInstance(title,title_font_url, description,description_font_url, image, background_colour);
```
That's it. Now you have custom typefaces to title & description text. If you wish to set no typeface to either texts then just add `null` to use default font in place of title_font_url/description_font_url.

## Set custom Typeface by using `@FontRes` - from version 5.1.0

With the [Pull Request #590](https://github.com/paolorotolo/AppIntro/pull/590), now you will be able to **apply custom fonts** only by providing the `@FontRes` ID (obtained from `R.fonts.<font_name>`).

For achieving that, you can simply do:
```java
String slideTitle = "Slide Title";
String slideDesc = "Slide Description";
@DrawableRes int image = R.drawable.image_first_slide;
@ColorInt int backgroundColor = R.color.white;
@FontRes int titleTypeface = R.font.raleway;
@FontRes int descriptionTypeface = R.font.raleway_semibold;
AppIntroFragment.newInstance(slideTitle, titleTypeface, slideDesc, 
                             descriptionTypeface, image, backgroundColor);
```

Also, with `SliderPage` you can define that custom font by using the **provided methods** and/or **constructors**, as shown below:

```java
@FontRes int titleTypeface = R.font.raleway;
@FontRes int descriptionTypeface = R.font.raleway_semibold;
SliderPage sliderPage = new SliderPage();
// All other params defined here
// Define the typeface
sliderPage.setTitleTypefaceFontRes(titleTypeface);
sliderPage.setDescTypefaceFontRes(descriptionTypeface);
AppIntroFragment.newInstance(sliderPage); // Recommended use constructor
```

This method is exactly the same for class ```AppIntro2Fragment```. If you inherit from class, you can perfectly use the **same methods** for applying custom fonts (you can put the `@FontRes` via `SliderPage` class methods as shown below).

**Set typeface to Done & Skip button**

If you wish to change the Typeface of Skip and Done Text in AppIntro layout, here is the way to do it.
```java
//To set custom typeface to Skip button text.
setSkipTextTypeface("OpenSans-Light.ttf"); // URL of font file in Assets folder.

//To set custom typeface to Done button text.
setDoneTextTypeface("OpenSans-Light.ttf"); // URL of font file in Assets folder.

// From AppIntro version 5.1.0 you can use also this methods
setSkipTextTypeface(R.font.arial);
setDoneTextTypeface(R.font.roboto);
```
