# WanderTab
Simple Android sample app demonstrating a tabbed UI with fragments showing lists of tourist places.

## Highlights
- Tabbed navigation using a ViewPager and TabLayout.
- Each tab is a Fragment that displays a list of places using a custom adapter and model:
  - [`com.example.wandertab.MainActivity`](app/src/main/java/com/example/wandertab/MainActivity.java)
  - [`com.example.wandertab.FragmentAdapter`](app/src/main/java/com/example/wandertab/FragmentAdapter.java)
  - [`com.example.wandertab.Data`](app/src/main/java/com/example/wandertab/Data.java)
  - [`com.example.wandertab.DataAdapter`](app/src/main/java/com/example/wandertab/DataAdapter.java)

## Key files
- App module build config: [app/build.gradle](app/build.gradle)
- Project Gradle: [build.gradle](build.gradle) and [gradle/wrapper/gradle-wrapper.properties](gradle/wrapper/gradle-wrapper.properties)
- Layouts:
  - [app/src/main/res/layout/activity_main.xml](app/src/main/res/layout/activity_main.xml)
  - [app/src/main/res/layout/list_view.xml](app/src/main/res/layout/list_view.xml)
  - [app/src/main/res/layout/data_list.xml](app/src/main/res/layout/data_list.xml)
- Strings and resources: [app/src/main/res/values/strings.xml](app/src/main/res/values/strings.xml)

## Build & run
- From a terminal (Linux/macOS):
  - `./gradlew assembleDebug`
- From Windows:
  - `gradlew.bat assembleDebug`
- Or open the project in Android Studio and run the app on an emulator or device.

## Tests
- Unit test example: [app/src/test/java/com/example/wandertab/ExampleUnitTest.java](app/src/test/java/com/example/wandertab/ExampleUnitTest.java)
- Instrumented test example: [app/src/androidTest/java/com/example/wandertab/ExampleInstrumentedTest.java](app/src/androidTest/java/com/example/wandertab/ExampleInstrumentedTest.java)

## Notes
- Minimum SDK and other app config are in [app/build.gradle](app/build.gradle).
- Uses AndroidX (see [gradle.properties](gradle.properties)).