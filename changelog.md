# Changelog

## 2.4

* Show motherboard VRM/MOSFET temperature in the stats window and configurable fullscreen panel
* List motherboard temperature sensor names in the debug log and make the VRM sensor configurable
* Update TraceEvent, System.Management and test dependencies
* Add tag-based releases and run tests on every push to main and pull request

## 2.3

* Windows 10 support

## 2.2

* The full-screen overlay is off by default
* Bugfixs

## 2.1

* Support graphics built into the processor (Intel, AMD Ryzen with Radeon).

## 2.0

* Rewrite location for the sun and weather comes from Windows location (or the default location set in Windows) instead of the IP address
* Stats window marks values past a threshold with the Windows accent colour
* Add accent color for aura lighting in submenu
* Optimise spinner frames downscaled to 96 px

## 1.7

* Add lighting for Gigabyte RGB Fusion 2, MSI Mystic Light (boards from 2020), ASRock Polychrome and Nollie
* Update Menu for lighting options
* Reorganase config, please delete the old config.conf for recreate!

## 1.6

* Add new spinners: Football and Wheel
* Sun and Moon now is colored
* Bugfix

## 1.5

* Add Aura argb controll if supported
* Add Spinner Sun \& Moon
* Bugfix

## 1.4

* Bugfix

## 1.3

* Carry the PawnIO driver in the installer instead of fetching it on the machine
* Fix install and update master
* Update icon location
* Redesign code classes



## 1.2

* Fix the installer if it found older version
* Update log events
* Optimisation



## 1.1

* Rename the \[AppearanceFullScreen] section to \[FullScreenOverlay]
* Add BlackListApplications to exclude from FullscreenOverlay



## 1.0.0

* Now we have installs
* Fix GPU Mem sensor



## 0.7.0

* Read the brightness of monitors that refuse the high-level call, over VCP 10
* Add Ctrl+F1/F2 for keyboards without brightness keys, configurable in BrightnessKeys
* Show the case fan speeds in the readings line of the log
* Ship an msi installer: it carries the PawnIO driver, asks whether to install for everyone or for you alone, where to put it, which shortcuts to make, and offers to start the app when it finishes



## 0.6.2

* Fix system fan in CPU string
* Fix the sensor list not being saved on the first run



## 0.6.1

* Fix monitor speakers over USB-C and docking stations: the connection was read as a silent one
* Fix the brightness and volume key and OSD
* Fix names like "Generic PnP Monitor"



## 0.6.0

* Add an HDR switch to the tray menu for each monitor
* Leave the virtual screen of a remote session out of the HDR menu: it claimed HDR and took no switch
* Log a remote session, and say in the log when a screen took no DDC/CI command



## 0.5.1

* Fix spinner frames drifting about the tray icon as they turn
* Show the version in the About window with a v prefix



## 0.5.0

* Add translations
* Customisable fullscreen monitor
* Add AMD CPU support
* Add update check with a notification and a link to the release
* Add a notification when the app cannot start, with a link to the log
* Add IPv6 addresses
* Add CPU and GPU load thresholds, DDC volume switch and text shadow to the config



## 0.1.0

* Initial code

