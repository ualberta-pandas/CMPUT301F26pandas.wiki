
NOTE: External links listed here are not necessarily stable and may break.

# Naming
### Classes
Use the class names established in the CRC cards.

If a needed class is not represented in the CRC cards, follow the existing naming convention: use upper camel case (`UpperCamelCase`), using relevant terms that are already being used (i.e. don't use the term ”booking” when “reservation” is the established term in other classes).
In this case, implement the CRC card or note that it needs to be implemented, so that the CRC cards remain up to date.
### Variables
Use lower camel case (`lowerCamelCase`)


# Comments
### Documentation
For every class and function, provide documentation with KDoc syntax before it
```
/**
* Summary of the class or function
* 
* Detailed description of the class/function and its operation
* 
* @Block tags (see below)
*/
```

Block tags should convey important information about the class or function, such as:
- `@param parameterName` - Specifies a parameter 
- `@return` - Specifies what a function returns
- `@property propertyName` - Specifies a property of the class
- `@constructor` - Specifies how a constructor for the class works/initializes an instance of the class

For this project, we are required to at least include documentation of classes and their public methods.

For more information and examples, see the [lab 6 slides](https://ualberta-cmput301.github.io/labs/slides/2026-Lab%206%20Slides%20v3.pdf), and [KDoc info](https://kotlinlang.org/docs/kotlin-doc.html).
### Other Comments
Other comments/comment styles can be used throughout code to further explain or note things, but ensure comments are clear and understandable.


# Tests
Test cases and their enclosing files should be named clearly, and the purpose of the test should be clear just from reading the test name.

Tests are required for models and controllers.

Though UI tests may not be necessary, it may be useful to include test tags (`Modifier.testTag("UIElementName")`) for interactable composable elements, and write tests using them.

For more information and examples, see the [lab 6 slides](https://ualberta-cmput301.github.io/labs/slides/2026-Lab%206%20Slides%20v3.pdf), [lab 6 walkthrough](https://github.com/cmput301-f26/lab-06/blob/main/lab-06-description.md), [lab 7 slides](https://ualberta-cmput301.github.io/labs/slides/2026-Lab%207%20Slides.pdf), [lab 7 walkthrough](https://github.com/cmput301-f26/lab-07/blob/main/lab-07-description.md), [lab 8 slides](https://ualberta-cmput301.github.io/labs/slides/2026-Lab%208%20Slides.pdf), [lab 8 walkthrough](https://github.com/cmput301-f26/lab-08/blob/main/lab-08-description.md), [JUnit info](https://junit.org/junit4/), [Android Studio Local Unit Tests](https://developer.android.com/training/testing/local-tests), [Android Compose UI Testing](https://developer.android.com/develop/ui/compose/testing), and [Android Compose UI Testing Cheatsheet](https://developer.android.com/develop/ui/compose/testing-cheatsheet).

# Commits
In your commit message:
- Include which files you created or modified
- Include which functions or classes you created or modified
- If the commit is not the initial implementation/creation of something, state what the purpose of the modification was

Try not to include several unrelated changes in one commit

# CI Pipeline
- Your branch must compile
- Your pull request must have at least 1 reviewer approval
- Your branch must be up to date (i.e., rebase)

# Other Resources
- [Android Navigation with Compose](https://developer.android.com/develop/ui/compose/navigation)