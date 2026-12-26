# Third-party sources

Source code of the open-source components that come with Rakione's download and
whose licenses (GPL, LGPL, MPL) ask for it to be offered. They are the work of
their own authors, under their own licenses. Rakione itself is not in here.

Each folder is one component at the version in the download:

- the source files, unchanged, as named by the component's build recipe;
- the recipe (`PKGBUILD`) and patches Arch Linux built it with.

Good to know:

- `VERSIONS.txt` lists the versions. Each release of Rakione has its own tag here.
- `ffmpeg` is built without its GPL parts; its `README.txt` has the options.
- `reduced-packages` has the recipes of the few packages that were built with
  fewer features (such as `gtk4-mini`).
- `GIT-SOURCES.txt` in a folder names the repository and commit an archive was
  made from.
- Files over 95 MB are split. Join them with `cat NAME.part* > NAME`.
