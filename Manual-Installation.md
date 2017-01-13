How to manually implement IEM
=============================

This page is intended for those who wish to manually implement the IEM hook into the Android source code. This guide assumes that you have already clone the appropriate repo from [AOSP](https://source.android.com/source/initializing.html) and know how to compile it. If you just want to write your own user firewall and don't care about making your own custom Android image with IEM, see the other guides on the [main page](Home).

This repository currently contains branches for the following versions of Android:

* [5.0.2-r1](https://bitbucket.org/carter-yagemann/intentio-ex-machina/src/?at=5.0.2-r1)
* [5.1.1-r1](https://bitbucket.org/carter-yagemann/intentio-ex-machina/src/?at=5.1.1-r1)

If you wish to implement IEM in a different version of Android, then you'll have to fork the [master branch](https://bitbucket.org/carter-yagemann/intentio-ex-machina/src/?at=master).

Once you have your AOSP repo and the correct branch of IEM, you'll have to manually replace each AOSP Java file with the corresponding IEM Java file:

IntentFirewall.java: `./frameworks/base/services/core/java/com/android/server/firewall/IntentFirewall.java`

ActivityManagerService.java: `./frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java`

ActivityStackSupervisor.java: `./frameworks/base/services/core/java/com/android/server/am/ActivityStackSupervisor.java`

ActiveServices.java: `./frameworks/base/services/core/java/com/android/server/am/ActiveServices.java`

BroadcastQueue.java: `./frameworks/base/services/core/java/com/android/server/am/BroadcastQueue.java`

Intent.java: `./frameworks/base/core/java/android/content`

All paths are relative to the AOSP repo's home directory. Once you've replaced all the files, simply compile away!