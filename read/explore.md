---
title: 探索
nav_order: 5000
has_children: true
---


# 探索




## Plasma

| Plasma |
| ------ |
| [Plasma Desktop](https://kde.org/plasma-desktop/) |
| [Plasma Mobile](https://plasma-mobile.org/) |
| [Plasma Plasma Bigscreen](https://plasma-bigscreen.org/) |




## Documentation

| [Documentation](https://develop.kde.org/docs/) |
| ------------- |
| [Plasma themes and plugins](https://develop.kde.org/docs/plasma/) |
| [Plasma Desktop scripting](https://develop.kde.org/docs/plasma/scripting/) |
| [KWin scripting tutorial](https://develop.kde.org/docs/plasma/kwin/) |




## Source Code

| Source Code | GitHub |
| ----------- | ------ |
| [kwin](https://invent.kde.org/plasma/kwin) | [GitHub](https://github.com/KDE/kwin) |
| [aurorae](https://invent.kde.org/plasma/aurorae) | [GitHub](https://github.com/KDE/aurorae) |
| [plasma-workspace](https://invent.kde.org/plasma/plasma-workspace) | [GitHub](https://github.com/KDE/plasma-workspace) |
| [plasma-desktop](https://invent.kde.org/plasma/plasma-desktop) | [GitHub](https://github.com/KDE/plasma-desktop) |
| [kded](https://invent.kde.org/frameworks/kded) | [GitHub](https://github.com/KDE/kded) |
| [kglobalacceld](https://invent.kde.org/plasma/kglobalacceld) | [GitHub](https://github.com/KDE/kglobalacceld) |
| [plasma-integration](https://invent.kde.org/plasma/plasma-integration) | [GitHub](https://github.com/KDE/plasma-integration) |
| [libplasma](https://invent.kde.org/plasma/plasma-integration) | [GitHub](https://github.com/KDE/libplasma) |
| [kpackage](https://invent.kde.org/frameworks/kpackage) | [GitHub](https://github.com/KDE/kpackage) |
| [kconfig](https://invent.kde.org/frameworks/kconfig) | [GitHub](https://github.com/KDE/kconfig) |




## Source Code / Plasma

| Plasma Core | GitHub |
| ----------- | ------ |
| [plasma-workspace](https://invent.kde.org/plasma/plasma-workspace) | [GitHub](https://github.com/KDE/plasma-workspace) |
| [libplasma](https://invent.kde.org/plasma/plasma-integration) | [GitHub](https://github.com/KDE/libplasma) |
| [kpackage](https://invent.kde.org/frameworks/kpackage) | [GitHub](https://github.com/KDE/kpackage) |
| [kconfig](https://invent.kde.org/frameworks/kconfig) | [GitHub](https://github.com/KDE/kconfig) |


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




## kwin_wayland

| kwin_wayland | GitHub |
| ------------ | ------ |
| kwin / src / [main.cpp](https://invent.kde.org/plasma/kwin/-/blob/master/src/main.cpp) | [GitHub](https://github.com/KDE/kwin/blob/master/src/main.cpp) |




## startplasma-wayland

| startplasma-wayland | GitHub |
| ------------------- | ------ |
| plasma-workspace / startkde / [startplasma.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/startkde/startplasma.cpp) | [GitHub](https://github.com/KDE/plasma-workspace/blob/master/startkde/startplasma.cpp) |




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

See: [plasma-shell-package](https://samwhelp.github.io/note-about-kde-plasma/read/explore/key-point/plasma-shell-package.html)




## bin

run

``` sh
dpkg -L plasma-workspace | grep '/usr/bin/'
```

show

```
/usr/bin/gmenudbusmenuproxy
/usr/bin/kcminit
/usr/bin/kcolorschemeeditor
/usr/bin/kde-systemd-start-condition
/usr/bin/kfontinst
/usr/bin/kfontview
/usr/bin/krunner
/usr/bin/ksmserver
/usr/bin/ksplashqml
/usr/bin/plasma-apply-colorscheme
/usr/bin/plasma-apply-cursortheme
/usr/bin/plasma-apply-desktoptheme
/usr/bin/plasma-apply-lookandfeel
/usr/bin/plasma-apply-wallpaperimage
/usr/bin/plasma-interactiveconsole
/usr/bin/plasma-localegen-helper
/usr/bin/plasma-shutdown
/usr/bin/plasma_session
/usr/bin/plasma_waitforname
/usr/bin/plasmashell
/usr/bin/plasmawindowed
/usr/bin/startplasma-wayland
/usr/bin/xembedsniproxy
/usr/bin/kcminit_startup
/usr/bin/lookandfeeltool
```




## plasma-interactiveconsole

run

``` sh
plasma-interactiveconsole --help
```

show

```
Usage: plasma-interactiveconsole [options]

Options:
  --plasma
  --kwin
  -h, --help  Displays help on commandline options.
  --help-all  Displays help, including generic Qt options.
```


| Documentation |
| ------------- |
| [Plasma Desktop scripting](https://develop.kde.org/docs/plasma/scripting/#running-scripts) |
| [KWin scripting tutorial](https://develop.kde.org/docs/plasma/kwin/#quick-start-desktop-console) |
