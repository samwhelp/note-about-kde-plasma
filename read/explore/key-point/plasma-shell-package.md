---
title: 探索::關鍵點::plasma-shell-package
nav_order: 5010
has_children: false
parent: 探索::關鍵點
grand_parent: 探索
---


# 探索::關鍵點::plasma-shell-package




## Subject

* [Dir Path](#dir-path)
* [Documentation](#documentation)
* [Source Code](#source-code)
* [plasmashell](#plasmashell)
* [Explore](#explore)




## Dir Path

| Dir Path |
| -------- |
| `/usr/share/plasma/shells/` |




## Documentation

| [Documentation](https://develop.kde.org/docs/) |
| ------------- |
| [Plasma themes and plugins](https://develop.kde.org/docs/plasma/) |
| [Plasma Desktop scripting](https://develop.kde.org/docs/plasma/scripting/) |
| [KWin scripting tutorial](https://develop.kde.org/docs/plasma/kwin/) |




## Source Code

| Plasma Core | GitHub |
| ----------- | ------ |
| [plasma-workspace](https://invent.kde.org/plasma/plasma-workspace) | [GitHub](https://github.com/KDE/plasma-workspace) |


| Plasma Implement | GitHub |
| ---------------- | ------ |
| [plasma-desktop](https://invent.kde.org/plasma/plasma-desktop) | [GitHub](https://github.com/KDE/plasma-desktop) |
| [plasma-mobile](https://invent.kde.org/plasma/plasma-mobile) | [GitHub](https://github.com/KDE/plasma-mobile) |
| [plasma-bigscreen](https://invent.kde.org/plasma/plasma-bigscreen) | [GitHub](https://github.com/KDE/plasma-bigscreen) |


| Plasma Desktop Shell |
| -------------------- |
| [/usr/share/plasma/shells/org.kde.plasma.desktop/](https://invent.kde.org/plasma/plasma-desktop/-/tree/master/desktoppackage) |
| [/usr/share/plasma/shells/org.kde.plasma.desktop/metadata.json](https://invent.kde.org/plasma/plasma-desktop/-/blob/master/desktoppackage/metadata.json) |
| [/usr/share/plasma/shells/org.kde.plasma.desktop/contents/](https://invent.kde.org/plasma/plasma-desktop/-/tree/master/desktoppackage/contents) |


| Plasma Mobile Shell |
| ------------------- |
| [/usr/share/plasma/shells/org.kde.plasma.mobileshell/](https://invent.kde.org/plasma/plasma-mobile/-/tree/master/shell) |
| [/usr/share/plasma/shells/org.kde.plasma.mobileshell/metadata.json](https://invent.kde.org/plasma/plasma-mobile/-/blob/master/shell/metadata.json) |
| [/usr/share/plasma/shells/org.kde.plasma.mobileshell/contents/](https://invent.kde.org/plasma/plasma-mobile/-/tree/master/shell/contents) |


| Plasma Bigscreen Shell |
| ---------------------- |
| [/usr/share/plasma/shells/org.kde.plasma.bigscreen/](https://invent.kde.org/plasma/plasma-bigscreen/-/tree/master/shell) |
| [/usr/share/plasma/shells/org.kde.plasma.bigscreen/metadata.json](https://invent.kde.org/plasma/plasma-bigscreen/-/blob/master/shell/metadata.json) |
| [/usr/share/plasma/shells/org.kde.plasma.bigscreen/contents](https://invent.kde.org/plasma/plasma-bigscreen/-/tree/master/shell/contents) |




## plasmashell

* `/usr/bin/plasmashell`

| plasmashell | GitHub |
| ----------- | ------ |
| plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp) | [GitHub](https://github.com/KDE/plasma-workspace/blob/master/shell/main.cpp) |
| plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp) | [GitHub](https://github.com/KDE/plasma-workspace/blob/master/shell/shellcorona.cpp) |

* [CMakeLists.txt](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/CMakeLists.txt#L67)

```
add_executable(plasmashell)
```

run

``` sh
plasmashell --help
```

show

```
Usage: plasmashell [options]
Plasma Shell

Options:
  -d, --qmljsdebugger          Enable QML Javascript debugger
  -n, --no-respawn             Do not restart plasma-shell automatically after
                               a crash
  -p, --shell-plugin <plugin>  Force loading the given shell plugin
  --replace                    Replace an existing instance
  --feedback                   Lists the available options for user feedback
  -h, --help                   Displays help on commandline options.
  --help-all                   Displays help, including generic Qt options.
  -v, --version                Displays version information.
  --author                     Show author information.
  --license                    Show license information.
  --desktopfile <file name>    The base file name of the desktop entry for this
                               application.
```




## Explore

* plasma-mobile / [plasma-mobile.service](https://invent.kde.org/plasma/plasma-mobile/-/blob/master/plasma-mobile.service)

``` sh
[Service]
ExecStart=/usr/bin/startplasmamobile
```


* plasma-mobile / bin / [startplasmamobile.in](https://invent.kde.org/plasma/plasma-mobile/-/blob/master/bin/startplasmamobile.in#L31-L33)

``` cpp
# start the shell
export PLASMA_DEFAULT_SHELL=org.kde.plasma.mobileshell
startplasma-wayland
```
