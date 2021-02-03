This template provides easily integrated [TeamCity Kotlin DSL](https://www.jetbrains.com/help/teamcity/kotlin-dsl.html) support. It allows you to make builds automatically on each commit.

# Requirements

You need to install [TeamCity](https://www.jetbrains.com/teamcity/) and [configure your project](https://github.com/KonH/GameJamTemplate/wiki/Starting-your-project).

# DSL configuration
# TeamCity configuration
1. Navigate to {teamcity-url}/admin/admin.html?item=projects
2. Click at "Create project":

<img src="https://media.githubusercontent.com/media/KonH/GameJamTemplate/master/Docs/Images/teamcity_ui_1.png" width="200"/>

3. Enter repository URL and your credentials
4. Enable synchronization with the VCS repository:

<img src="https://media.githubusercontent.com/media/KonH/GameJamTemplate/master/Docs/Images/teamcity_ui_2.png" width="720"/>

5. Now you can see all build configurations in TeamCity UI:

<img src="https://media.githubusercontent.com/media/KonH/GameJamTemplate/master/Docs/Images/teamcity_ui_3.png" width="720"/>

6. Configuration is done, now your builds will be produced automatically