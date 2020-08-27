# Integration Tests 

## Running the emulators 

```sh
firebase emulators:start --import=test/data
```



# Official Documentation

## Flutter 

[Testing Flutter apps - Flutter](https://flutter.dev/docs/testing)

- Unit Tests: Recipes
  - [An introduction to unit testing - Flutter](https://flutter.dev/docs/cookbook/testing/unit/introduction) 
  - [Mock dependencies using Mockito - Flutter](https://flutter.dev/docs/cookbook/testing/unit/mocking) 
- Widget Tests: Recipes
  - [An introduction to widget testing - Flutter](https://flutter.dev/docs/cookbook/testing/widget/introduction)
  - [Find widgets - Flutter](https://flutter.dev/docs/cookbook/testing/widget/finders) 
  - [Tap, drag, and enter text - Flutter](https://flutter.dev/docs/cookbook/testing/widget/tap-drag) 
- Integration Tests: Recipes
  - [An introduction to integration testing - Flutter](https://flutter.dev/docs/cookbook/testing/integration/introduction) 
  - [Handle scrolling - Flutter](https://flutter.dev/docs/cookbook/testing/integration/scrolling) 
  - [Performance profiling - Flutter](https://flutter.dev/docs/cookbook/testing/integration/profiling) 

### Flutter Libs 

- [flutter_test library - Dart API](https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html) 
- [flutter_driver library - Dart API](https://api.flutter.dev/flutter/flutter_driver/flutter_driver-library.html) 

## Dart 

[Dart testing | Dart](https://dart.dev/guides/testing)

### Packages 

- [test | Dart Package](https://pub.dev/packages/test) 
- [mockito | Dart Package](https://pub.dev/packages/mockito) 

# -> Copied from elsewhere, needs organising

Summary Articles 
=================

[Integration and Unit testing in Flutter](https://medium.com/@sagarsuri56/integration-and-unit-testing-in-flutter-f08e4bd961d5) 

[Flutter Automated Tests --- Getting Started - Better Programming - Medium](https://medium.com/better-programming/flutter-automated-tests-get-started-424aec9430b3) 

[Flutter Testing: Let's Observe - FlutterDevs - Medium](https://medium.com/flutterdevs/flutter-testing-lets-observe-544ec4347406) 

Cookbooks 
----------

[flutter_test_cookbook/README.md at master - gadfly361/flutter_test_cookbook](https://github.com/gadfly361/flutter_test_cookbook/blob/master/README.md) 

Videos 
-------

[Testing Flutter Applications - Rafał Ślósarz | Flutter Europe - YouTube](https://www.youtube.com/watch?v=vl0CbG_-Ny8)

Matchers 
=========

[matcher library - Dart API](https://pub.dev/documentation/matcher/latest/matcher/matcher-library.html)

TDD
===

[Future Investment with Test-Driven Development](https://medium.com/@keziairenetesiman/increase-productivity-with-test-driven-development-d311c3a62838) 

[TDD Clean Architecture Course [2] -- First Unit Test, Entities & Use Cases](https://www.reddit.com/r/FlutterDev/comments/cx5vh0/tdd_clean_architecture_course_2_first_unit_test/) 

[Flutter TDD Clean Architecture Course [3] -- Domain Layer Refactoring - YouTube](https://www.youtube.com/watch?v=Mmq72a0h4jk&feature=youtu.be) 

[Flutter: TDD with Unit Tests - Lawrence Tan  - Medium](https://medium.com/@lawrey/flutter-tdd-with-unit-tests-5aa73ec3bce5) 

[Flutter TDD Clean Architecture Course [1] -- Explanation & Project Structure -- Reso Coder](https://resocoder.com/2019/08/27/flutter-tdd-clean-architecture-course-1-explanation-project-structure/) 

[Learn Flutter Clean Architecture & TDD - Full Course (Flutter Tutorial) - YouTube](https://www.youtube.com/watch?v=dc3B_mMrZ-Q) 

Unit Tests 
===========

[Unit Testing With Flutter: Getting Started | raywenderlich.com](https://www.raywenderlich.com/6926998-unit-testing-with-flutter-getting-started?utm_campaign=rw-weekly-issue-&utm_medium=email&utm_source=rw-weekly)

[Unit testing in Flutter: http requests](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=29af81c5ae&e=ac8e70f83b) 

[Unit testing in Flutter: bloc pattern](https://medium.com/@danaya/unit-testing-in-flutter-bloc-pattern-c3643eedd5d1?source=email-7b8c0628557b-1554397275761-digest.reader------0-59------------------82b7299d_1040_4ccd_9401_430c2e5880f2-16&sectionName=recommended) 

[Understanding Async in Flutter Tests](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=3f8190c79f&e=ac8e70f83b) 

[Better Unit Testing in Flutter using Abstraction](https://medium.com/flutter-community/better-unit-testing-in-flutter-using-abstraction-ca4d0b7732d0)

Widgets Tests 
==============

[Testing Widgets with Flutter. Basics](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=85c313ffd3&e=ac8e70f83b) 

[Testing Widgets with Flutter. Ensure Visible.](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=da17dbc259&e=ac8e70f83b) 

[Testing tidbit - Writing widget tests for navigation events](https://iirokrankka.com/2018/08/22/writing-widget-tests-for-navigation-events/) 

[Flutter widget tests: a practical example](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=e1eb945c19&e=ac8e70f83b) 

[Event Loop in Widget Tester - Flutter - Medium](https://medium.com/flutter/event-loop-in-widget-tester-50b3ca5e9fc5) 

Golden Tests
------------

[Flutter: Golden tests --- compare Widgets with Snapshots](https://medium.com/@ksheremet/flutter-golden-tests-compare-widgets-with-snapshots-27f83f266cea?source=email-7b8c0628557b-1555351896017-digest.reader------0-1------------------03713f17_ea95_4537_a6e8_eae41378b838-4&sectionName=collection) 

[eBay Motors: Screenshot Testing with Flutter](https://tech.ebayinc.com/engineering/ebay-motors-screenshot-testing-with-flutter/)

### Golden files 

[Test your Flutter widgets using golden files - Martin Kamleithner - Medium](https://medium.com/@martin.kamleithner/test-your-flutter-widgets-using-golden-files-b533ac0de469) 

flutter_ test 

-   Uses [HttpOverrides](https://api.flutter.dev/flutter/dart-io/HttpOverrides-class.html) to provide mock httpclients during tests

-   It is possible to override globally, see [discussion](https://github.com/flutter/flutter/issues/19588) 

-   A good example is <https://github.com/roughike/image_test_utils> 

tester 
-------

We can flush micro tasks with: 

[idle method - WidgetTester class - flutter_test library - Dart API](https://api.flutter.dev/flutter/flutter_test/WidgetTester/idle.html)

use tester.runAsync if doing real async work

examples  
----------

Remi Rouselett Tweet: 

I love how[  #Flutter](https://twitter.com/search?q=%23Flutter)'s widget tests can do fairly complex layout/animations tests

It's a lot easier than in the other techs I'm used to![](https://lh6.googleusercontent.com/3fxZff4h7Uy9rwGKWxQGW-Lc87C-p2UMlVIRrSRZWVDFWTbjf--0jSpvq3L5Qz7x4Nn-J835-jnjYOAuogc8FJXR2M2HKIKSBl1ou1K6ej3CyvHmN3phCJIGPs0qllkq815RKITW)

Flutter Driver / Integration Tests 
===================================

[flutter_driver library](https://docs.flutter.io/flutter/flutter_driver/flutter_driver-library.html) 

[Testing Flutter UI with Flutter Driver](https://medium.com/flutter-community/testing-flutter-ui-with-flutter-driver-c1583681e337) 

[brianegan](https://github.com/brianegan)/[flutter_architecture_samples](https://github.com/brianegan/flutter_architecture_samples) > [Integration tests](https://github.com/brianegan/flutter_architecture_samples/tree/master/integration_tests) 

[Testing gestures using Flutter driver](https://medium.com/flutter-community/testing-gestures-using-flutter-driver-b37981c24366) 

[Blazingly Fast Flutter Driver Tests - Flutter Community - Medium](https://medium.com/flutter-community/blazingly-fast-flutter-driver-tests-5e375c833aa) 

[Integration tests with flutter and Dart - Albert Oboh - Medium](https://medium.com/@bertoboh/integration-tests-with-flutter-and-dart-3da8956d4cb5) 

[Blazing Fast Driver Tests - made easy - Flutter Community - Medium](https://medium.com/flutter-community/blazing-fast-driver-tests-made-easy-1b8c0ccf211b) 

[Extending Flutter Driver with custom commands - The Guild](https://www.theguild.nl/extending-flutter-driver-with-custom-commands/)

Debugging Integration Tests
---------------------------

### With Android Studio 

[Hot Reload For Flutter Integration Tests](https://medium.com/flutter-community/hot-reload-for-flutter-integration-tests-e0478b63bd54) 

-   Needed to add --disable-service-auth-codes 

-   Port may need to be 8888 - I had tried using 8889 and was having problems, could have been coincidence that changing to 8888 fixed the problem

My setup that worked: 

![](https://lh6.googleusercontent.com/npofw7k2ESSKr5Jzy_EzQuIgNjaeS1g8xtfqSxh3IYpd0ylUTjDo2S4N_aeMurrvmR5rIRUnamj7LxvMi6__tFqF1vuZgmhY6ClD0tL4KEg_klikvbNNFKqIfGztvbGVXHtUaW64)

![](https://lh3.googleusercontent.com/WE_x62GEhO2g1msIszKwjpXc9riOv_Z77sDdpNxWyaF1qxsHoKKxZYv8OwSh4w3Pf1si4ezBn_Cp8n5dd8gGnuhx_YkG0NRJ0FScjCpTzW_5t36rVbV8dTB5wvkFUy7RtLX67c_p)

### with VSCode 

See also Toolchain > IDEs > [VSCode](https://docs.google.com/document/d/1rtFzX4uFHd1ZrPO08KHpcaneo5l-064JP07cEQh0NWk/edit#heading=h.8qqqnmax2b6s)

Added a macro using [this](https://marketplace.visualstudio.com/items?itemName=geddski.macros) extension that restarts the app and opens the debug options

"macros": {

       "restartIntegrationTest": [

           "flutter.hotRestart",

           "workbench.action.debug.selectandstart",

       ]

   }

And a keyboard shortcut that uses the macro 

{

  "key": "cmd+d",

  "command": "macros.restartIntegrationTest"

}

This allows me to wait till the restart finishes then hit enter to launch my Driver config - around 2-3 seconds wait vs. 15-20 for flutter driver from command line and more importantly, allows debugging

Flutter Driver currently has no way to interact with UI from plugins (eg. signing in etc.) 

-   Apparently can access adb from test script 

<https://github.com/flutter/flutter/issues/12561>

[Testing gestures using Flutter driver](https://medium.com/flutter-community/testing-gestures-using-flutter-driver-b37981c24366) 

Open Questions 
---------------

-   how to test middleware / services combo (with real services code)?  Note: difficult because my integration tests all mock the services to reduce flakiness 

-   eg. I had a bug where a service function was handling errors and the middleware was also handling the errors but never received them 

-   Solution: this is where e2e tests come in - create a test project with firebase and run a subset of the integration tests with real services

Web Testing 
============

<https://dart.dev/guides/testing#web-testing>

Performance Testing 
====================

[Performance testing of Flutter apps - Flutter - Medium](https://medium.com/flutter/performance-testing-of-flutter-apps-df7669bb7df7) 

[Profiling Flutter Applications Using the Timeline](https://medium.com/flutter/profiling-flutter-applications-using-the-timeline-a1a434964af3)

[Stopwatch class - dart:core library - Dart API](https://api.flutter.dev/flutter/dart-core/Stopwatch-class.html) 

Mocking 
========

-   [Take your Flutter tests to the next level with abstract classes and dependency injection](https://medium.com/coding-with-flutter/take-your-flutter-tests-to-the-next-level-e2fb15641809) 

-   Tutorial how to test with firebase #15245

-   <https://github.com/flutter/flutter/issues/15245> 

Create categories for the following: 

-   [Automated testing using ATDD in Flutter](https://medium.com/@darshankawar/automated-testing-using-atdd-in-flutter-21d4d0cf5df6?source=email-7b8c0628557b-1556475100382-digest.reader------1-1------------------46f6cc8d_70b1_498b_95dd_f8ea97536a08-4&sectionName=collection) 

-   [Adding testing to a Flutter app](https://medium.com/@domesticmouse/adding-testing-to-a-flutter-app-8a0b2dd8bcf2) 

-   [Testing Flutter Apps - Making Sure Your Code Works (The Boring Flutter Development Show, Ep. 21)](https://flutterweekly.us17.list-manage.com/track/click?u=c8d8d18b6e2c6316ddc1d48a0&id=aa65c69121&e=ac8e70f83b)

Test Data 
==========

[minimaxir/big-list-of-naughty-strings: The Big List of Naughty Strings is a list of strings which have a high probability of causing issues when used as user-input data.](https://github.com/minimaxir/big-list-of-naughty-strings)
