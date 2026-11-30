# Aliasist Files Abductor

Files Abductor is my desktop download manager for Linux and Windows. Grab videos and audio from YouTube and direct links through a clean window, or use the CLI if you're scripting things.

I use this repository to host the public release installers. The download buttons on [aliasist.com](https://www.aliasist.com) link straight here. The application source code lives in a private repo.

## Install

Grab the latest installer for your system from the [releases page](https://github.com/aliasist/files-abductor/releases/latest).

| Platform | File |
| --- | --- |
| Linux (AppImage) | `Aliasist.Files.Abductor-<version>.AppImage` |
| Linux (Snap) | `aliasist-files-abductor_<version>_amd64.snap` |
| Windows | `Aliasist.Files.Abductor.Setup.<version>.exe` |

### Linux (AppImage)

```bash
chmod +x Aliasist.Files.Abductor-*.AppImage
./Aliasist.Files.Abductor-*.AppImage
```

### Linux (Snap)

```bash
sudo snap install --dangerous aliasist-files-abductor_*_amd64.snap
```

`--dangerous` is needed because this installs from a local snap package instead of the Snap Store, so it doesn't carry a store signature.

### Windows

Run the `.exe` installer. It isn't code-signed, so Windows SmartScreen will show a warning on first launch. Click **More info**, then choose **Run anyway**.

## Releasing a new version

Tags here are plain `vX.Y.Z`. Don't add a leading `#`; the old `#v2.7.0` tag caused URL-encoding issues on the website.

```bash
gh release create v<version> -R aliasist/files-abductor \
  --title "Aliasist Files Abductor <version>" \
  --notes "..." \
  <AppImage> <snap> <exe>
```

After creating the release, update `releaseBaseUrl` and the filenames in `src/content/homepage.ts` in the website repo, rebuild, and check that the download buttons return a `200` before announcing.

## Contact

[aliasist.com](https://www.aliasist.com) | dev@aliasist.com
