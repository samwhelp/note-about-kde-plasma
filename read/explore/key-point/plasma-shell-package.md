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
* [Experiment](#experiment)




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
| [libplasma](https://invent.kde.org/plasma/libplasma) | [GitHub](https://github.com/KDE/libplasma) |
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

> plasma-mobile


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




> plasma-bigscreen


* plasma-bigscreen / bin / [plasma-bigscreen-wayland.desktop.cmake](https://invent.kde.org/plasma/plasma-bigscreen/-/blob/master/bin/plasma-bigscreen-wayland.desktop.cmake#L5)

``` ini
Exec=@CMAKE_INSTALL_FULL_LIBEXECDIR@/plasma-dbus-run-session-if-needed ${CMAKE_INSTALL_FULL_BINDIR}/plasma-bigscreen-wayland
```

* plasma-bigscreen / bin / [plasma-bigscreen-wayland.in](https://invent.kde.org/plasma/plasma-bigscreen/-/blob/master/bin/plasma-bigscreen-wayland.in#L8-L11)

``` sh
# Source Bigscreen common environment
. plasma-bigscreen-common-env

startplasma-wayland --xwayland --libinput --exit-with-session=@KDE_INSTALL_FULL_LIBEXECDIR@/startplasma-waylandsession

```


* plasma-bigscreen / bin / [plasma-bigscreen-common-env](https://invent.kde.org/plasma/plasma-bigscreen/-/blob/master/bin/plasma-bigscreen-common-env#L16)

``` sh
export PLASMA_DEFAULT_SHELL=org.kde.plasma.bigscreen
```




> plasmashell

* plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp#L3003-L3013)

``` cpp

QString ShellCorona::defaultShell()
{
    KSharedConfig::Ptr startupConf = KSharedConfig::openConfig(QStringLiteral("plasmashellrc"));
    KConfigGroup startupConfGroup(startupConf, u"Shell"_s);
    const QString defaultValue = qEnvironmentVariable("PLASMA_DEFAULT_SHELL", u"org.kde.plasma.desktop"_s);
    QString value = startupConfGroup.readEntry("ShellPackage", defaultValue);

    // In the global theme an empty value was written, make sure we still return a shell package
    return value.isEmpty() ? defaultValue : value;
}

```


* plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp#L326-L361)

``` cpp

void ShellCorona::setShell(const QString &shell)
{
    if (m_shell == shell) {
        return;
    }

    m_shell = shell;

    ...略...

}

```


* plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp#L143)

``` cpp
        QCommandLineParser cliOptions;
```


* plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp#L150-L153)

``` cpp

        QCommandLineOption shellPluginOption(QStringList() << QStringLiteral("p") << QStringLiteral("shell-plugin"),
                                             i18n("Force loading the given shell plugin"),
                                             QStringLiteral("plugin"),
                                             ShellCorona::defaultShell());

```


* plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp#L162)

``` sh
        cliOptions.addOption(shellPluginOption);
```


* plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp#L175-L179)

``` sh

        corona.setShell(cliOptions.value(shellPluginOption));
        if (!corona.kPackage().isValid()) {
            qCritical() << "starting invalid corona" << corona.shell();
            return 1;
        }

```




## plasmashellrc

* `~/.config/plasmashellrc`

``` ini
[Shell]
ShellPackage=org.kde.plasma.desktop
```




## try

* there is no dir `/usr/share/plasma/shells/org.kde.plasma.desktop-test`

* [try-001](#try-001)
* [try-002](#try-002)
* [try-003](#try-003)


### try-001

``` sh
PLASMA_DEFAULT_SHELL=org.kde.plasma.desktop-test plasmashell
```

or run

``` sh
export PLASMA_DEFAULT_SHELL=org.kde.plasma.desktop-test

plasmashell
```

show

```
starting invalid corona "org.kde.plasma.desktop-test"
```


### try-002

run

``` sh
plasmashell -p org.kde.plasma.desktop-test
```

or run

``` sh
plasmashell --shell-plugin org.kde.plasma.desktop-test
```

show

```
starting invalid corona "org.kde.plasma.desktop-test"
```


### try-003


edit `~/.config/plasmashellrc`

``` ini
[Shell]
ShellPackage=org.kde.plasma.desktop-test
```

then run

``` sh
plasmashell
```

show

```
starting invalid corona "org.kde.plasma.desktop-test"
```

* plasma-workspace / shell / [main.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/main.cpp#L175-L179)

``` cpp
        corona.setShell(cliOptions.value(shellPluginOption));
        if (!corona.kPackage().isValid()) {
            qCritical() << "starting invalid corona" << corona.shell();
            return 1;
        }
```




## shell_package / layout.js


* plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp#L1121-L1128)

``` cpp

    script = m_testModeLayout;

    if (script.isEmpty()) {
        script = m_lookAndFeelPackage.filePath("layouts", QString(shell() + u"-layout.js"));
    }
    if (script.isEmpty()) {
        script = kPackage().filePath("defaultlayout");
    }

```


* libplasma / src / plasma / packagestructure / shell / [shellpackage.cpp](https://invent.kde.org/plasma/libplasma/-/blob/master/src/plasma/packagestructure/shell/shellpackage.cpp#L38)

``` cpp
        package->addFileDefinition("defaultlayout", QStringLiteral("layout.js"));
```

> See: Plasma Desktop scripting / [Running Scripts](https://develop.kde.org/docs/plasma/scripting/#running-scripts)

* `on first run`: when plasmashell is started without any pre-existing configuration, the script called layout.js in the shell package will be executed. By default the following script is used:

> shell_package=org.kde.plasma.desktop

```
/usr/share/plasma/shells/org.kde.plasma.desktop/contents/layout.js
```

> shell_package=other_name

``` sh
/usr/share/plasma/shells/${shell_package}/contents/layout.js
```





## look_and_fell / layout.js

* look_and_feel=org.kde.breeze.desktop

> shell_package=org.kde.plasma.desktop

```
/usr/share/plasma/look-and-feel/org.kde.breeze.desktop/contents/layouts/org.kde.plasma.desktop-layout.js
```

> shell_package=other_name

``` sh
/usr/share/plasma/look-and-feel/org.kde.breeze.desktop/contents/layouts/${shell_package}-layout.js
```


## config / plasma-appletsrc

* plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp#L697)

``` cpp
    KSharedConfig::Ptr conf = KSharedConfig::openConfig(QLatin1String("plasma-") + m_shell + QLatin1String("-appletsrc"), KConfig::SimpleConfig);
```


* plasma-workspace / shell / [shellcorona.cpp](https://invent.kde.org/plasma/plasma-workspace/-/blob/master/shell/shellcorona.cpp#L807)

``` cpp
    QString configFileName(u"plasma-" + m_shell + u"-appletsrc");
```


> shell_package=org.kde.plasma.desktop

```
~/.config/plasma-org.kde.plasma.desktop-appletsrc
```

> shell_package=other_name

``` sh
~/.config/plasma-${shell_package}-appletsrc
```




## Experiment

| Experiment |
| ---------- |
| [plasma-session](https://github.com/samwhelp/kde-plasma-adjustment/tree/main/experiment/plasma-session) |
