# Set up your Gradle build script
You can integrate and automatically download Ambience for your mod project using Gradle.
Just add the following to your build script (`build.gradle`):

## Repository
```gradle
repositories {
  ...  
  maven {
    url = 'https://jitpack.io'
  }
}
```

## Dependencies

```gradle
dependencies {
  implementation 'com.github.viniciusgf2:Ambience:1.15.2-SNAPSHOT'
}
```