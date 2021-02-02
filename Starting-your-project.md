## Minimal setup

You have three options:
- Click '[Use this template](https://github.com/KonH/GameJamTemplate/generate)' on the page and follow instructions
- Copy all content of this repository and start working
- Copy only required files inside your existing project:
    - Assets/Scripts/Editor
    - BuildPipeline
    - .nuke
    - build.cmd
    - build.ps1
    - build.sh

After it, I suggest you make a separate copy of your repository somewhere to operates with it without interruptions in the development process (Unity doesn't allow you to build a project in command-line mode while it's already opened in UI editor).

## Prepare upload dependencies (optional)

This step is required only if need to upload builds to [itch.io](https://itch.io) (motivation for this approach is described [here (https://github.com/KonH/GameJamTemplate/issues/1)).

You need to download [butler dependencies](https://github.com/KonH/GameJamTemplate/releases/download/1.0.0/Butler.zip) and save it in **./Butler** directory in your project.