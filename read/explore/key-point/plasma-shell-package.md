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




## Dir Path

| Dir Path |
| -------- |
| `/usr/share/plasma/shells/` |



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
