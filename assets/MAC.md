# Installing Aster on macOS

Aster needs macOS 15.6 or later.

1. Download `Aster.zip` from the [Releases page](https://github.com/aryan-madan/Aster/releases).
2. Drag `Aster.app` into your **Applications** folder.

## If macOS blocks Aster

Open **System Settings → Privacy & Security**, find the note about Aster and choose **Open Anyway**. You can also Control-click `Aster.app`, choose **Open**, and confirm.

If that does not help, remove the quarantine attribute in Terminal:

```sh
xattr -dr com.apple.quarantine "/Applications/Aster.app"
```

If you installed Aster somewhere else, replace the path with the app's actual location.

## Updates

Aster updates itself. Use **Aster › Check for Updates** in the menu bar, or let it find a new version on its own.

[← Back to the README](../README.md)
