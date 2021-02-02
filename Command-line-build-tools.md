To perform build actions, you need to open your terminal, navigate to your project location and run the provided commands.

## Build

Pull changes & build in a single command:

```
nuke --target BuildAfterUpdate
```

Pull changes only:

```
nuke --target Update
```

Build only:

```
nuke --target RunBuild
```

Change build [platform](https://docs.unity3d.com/ScriptReference/BuildTarget.html) (WebGL is used by default):

```
nuke --target RunBuild --platform StandaloneOSX
```

While the build is started, the version of your project was changed (short commit hash added at the end followed by a dot, like 1.0.0`.200a6a3`).
You can access that version via `Application.version` and show it somewhere in-game UI.

## Publish

To upload your game you need to create it in itch.io [dashboard](https://itch.io/game/new).

For the web version, you need to select **HTML** in **Kind of project**.

To perform an update and build before upload automatically:

```
nuke --target PublishAfterBuild --publishTarget TARGET
```

If you need to publish only:

```
nuke --target Publish --publishTarget TARGET
```

Where `TARGET` is a string like `username/game-name:platform` (for this sample it will be `konh/game-jam-template:html`).

When you publishing a build for the first time, you need to [authorize](https://itch.io/docs/butler/login.html) your machine.