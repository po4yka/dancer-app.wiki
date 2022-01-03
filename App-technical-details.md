The dependencies in the app:

* [Ktlint](https://github.com/pinterest/ktlint) for formatting.

    Ktlint is a static analysis tool from Pinterest that prevents bike shedding when it comes to code formatting. It also comes with a Gradle task to automatically format your entire codebase, if it can. The benefit of a tool like this is to ensure everyone on the team will have code formatted the same way, and there's no debating around white spaces, indentation, imports, etc.

    In this project the [JLLeitschuh](https://github.com/jlleitschuh/ktlint-gradle) Ktlint Gradle plugin is used.

    The following Gradle commands can be helpful:

    ```properties
    // Will format the codebase
    ./gradlew ktlintFormat

    // Will check if everything is formatted correctly
    ./gradlew ktlintCheck
    ```

* [Detekt](https://github.com/detekt/detekt) for code smells.

    Detekt is a static analysis tool that checks for code smells. Examples include magic numbers, complicated conditionals, long methods, long parameter lists, and so much more.

    To run a detekt validation, use the following Gradle command:

    ```properties
    ./gradlew detekt
    ```

* Git Hooks for automatically perform static analysis checks.

    This project has some Git hooks included inside the `git-hooks` folder. These hooks can be installed automatically via the Gradle commands `./gradlew copyGitHooks` and `./gradlew installGitHooks`. You can find these commands in `githooks.gradle`, but it's also good to know that the hooks are installed automatically just by running a clean task.

    There is a pre-commit hook that will automatically run Ktlint formatting over any modified Kotlin files. This way you can just commit your code and trust that formatting happens behind the scenes, without having to consciously worry about it.

    There is a pre-push hook that will run static analysis checks before any code is pushed up to the remote repository. This way, if you have any code smells, you can be alerted right away without waiting for the GitHub Actions to fail.

* [Gradle Versions Plugin](https://github.com/ben-manes/gradle-versions-plugin) for checking all dependencies for new versions.

    Ths is an extremely helpful plugin that will check all of the dependencies in the project, and see if they have any new versions. Currently, it is configured to only check for stable versions.

    To run this check, use the following Gradle command:

    ```properties
    ./gradlew dependencyUpdates
    ```

    This will print the updates to the console, as well as a text file you can read from if necessary.

* [GitHub Actions](https://github.com/features/actions) for running continuous integration and ensuring code quality with every PR.

    The Android Build workflow automates the core checks for the repository: compile, unit tests, lint checks. This is set to run on every push.

    The Android UI Tests is a separate workflow that is set to only run on pull request. This is because UI tests are slow and take up a lot of resources, so we only want to validate them when we're ready to merge changes into our base branch.
