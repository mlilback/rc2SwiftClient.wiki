The following steps are necessary to build a fresh checkout of this repository. The latest Xcode release plus [Carthage](https://github.com/Carthage/Carthage) and [Docker](https://store.docker.com/editions/community/docker-ce-desktop-mac) are required. 

* clone the repo (and if on command line, update sub projects)
* `carthage bootstrap --no-use-binaries --platform Mac`
* `touch config/Local.xcconfig`
* `(cd vendor/CollectionNotifier; ln -s ../../Carthage Carthage)`
* select a developer team for the following targets:
    * createHelpIndexx
    * MacClient
