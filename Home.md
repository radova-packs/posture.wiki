# Create New Package Guide

1. edit file `configs/builder.json` for application building or compiling.
2. edit file `configs/packer.toml` for website builder
3. Adjust lisense on repository, refering from upstream package. Delete default license before change.
4. if application compiling from source. use git submodule. Register git submodule at directory `builder/maker`
5. Fill README.md with package information, code of conduct, package dependencies, contribution and Package image overview.
6. Fill repo metadata at right bar sidebar of code tabs.
7. Change `assets/image/readme.webp` with application priview image.

## Warning
1. never edit manualy `.github`.
2. never make a manual release, this action will break system automation build. 