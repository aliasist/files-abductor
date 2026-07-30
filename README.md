# Aliasist Files Abductor

A desktop download manager for Linux and Windows — grab files from YouTube and
direct URLs through a simple GUI, with a CLI for scripted use.

This repository hosts the public release binaries. Downloads are linked from
[aliasist.com](https://www.aliasist.com). Application source lives in a private
repository.

## Install

Download the latest build for your platform from the
[releases page](https://github.com/aliasist/files-abductor/releases/latest).

| Platform | File |
| --- | --- |
| Linux (AppImage) | `Aliasist.Files.Abductor-<version>.AppImage` |
| Linux (Snap) | `aliasist-files-abductor_<version>_amd64.snap` |
| Windows | `Aliasist.Files.Abductor.Setup.<version>.exe` |

### Linux — AppImage

```bash
chmod +x Aliasist.Files.Abductor-*.AppImage
./Aliasist.Files.Abductor-*.AppImage
```

### Linux — Snap

```bash
sudo snap install --dangerous aliasist-files-abductor_*_amd64.snap
```

`--dangerous` is required because the package installs from a local file
rather than the Snap Store, so it carries no store signature.

### Windows

Run the `.exe` installer. It is unsigned, so SmartScreen warns on first launch
— choose **More info → Run anyway**.

## Releasing a new version

Tags here are plain `vX.Y.Z`. Do **not** reintroduce a leading `#`; the
original `#v2.7.0` tag forced URL-encoding workarounds in the website code.

```bash
gh release create v<version> -R aliasist/files-abductor \
  --title "Aliasist Files Abductor <version>" \
  --notes "..." \
  <AppImage> <snap> <exe>
```

Then update `releaseBaseUrl` and the filenames in `src/content/homepage.ts` in
the website repo, rebuild, and confirm the download buttons resolve to `200`
before announcing.

## Contact

[aliasist.com](https://www.aliasist.com) · dev@aliasist.com
