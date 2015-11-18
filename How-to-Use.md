# How to Use AppIntro
This will guide you through how to add AppIntro to your project and get set up.

## Add Gradle Dependency
```java
repositories {
    mavenCentral()
}

dependencies {
  compile 'com.github.paolorotolo:appintro:3.2.0'
}
```

## Set up Activity
AppIntro offers two types of Intros for you to use.

| Layout 1        | Layout 2           |
| :-------------: | :-------------: |
|<img src="https://github.com/PaoloRotolo/AppIntro/blob/master/art/intro.png" width="300">|<img src="https://github.com/PaoloRotolo/AppIntro/blob/master/art/layout2.png" width="300">|

To use these layouts, simply create a new Activity that overrides AppIntro or AppIntro2. Also note that you do not need to override onCreate because the library handles this for you. Just override init() and you'll be good. Here's code for each.

|Layout 1|Layout 2|
|--------|--------|
|```java
test();
```|Hi|
