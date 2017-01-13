My First User Firewall
======================

This guide covers how to make a user firewall app. It is assumed that you already know how to write a basic Android app.

User Firewall Service Template
------------------------------

Every user firewall needs to have a service which IEM can bind to. Here is a simple template to get you started:

```
#!java

package com.example.myfirstuserfirewall;

import android.app.Service;
import android.content.Intent;
import android.os.Binder;
import android.os.Bundle;
import android.os.Handler;
import android.os.IBinder;
import android.os.Message;
import android.os.Messenger;
import android.os.RemoteException;
import android.util.Log;

public class FirewallService extends Service {

    private final static String TAG = "MyFirstUFW";

    private final Messenger mMessenger = new Messenger(new ServiceHandler());

    private final static int CHECK_INTENT = 1;

    private final static int TYPE_ACTIVITY  = 0;
    private final static int TYPE_BROADCAST = 1;
    private final static int TYPE_SERVICE   = 2;

    /**
     * The main handler for the firewall service. IEM will deliver messages to here.
     */
    private final static class ServiceHandler extends Handler {
        @Override
        public void handleMessage(Message msg) {
            switch (msg.what) {
                case CHECK_INTENT:
                    // Check intent
                    Bundle data = msg.getData();
                    Bundle rData = null;
                    if (data != null)
                        rData = checkIntent(data);
                    // Send response
                    if (rData != null && msg.replyTo != null) {
                        Message response = Message.obtain(null, CHECK_INTENT);
                        response.setData(rData);
                        try {
                            msg.replyTo.send(response);
                        } catch (RemoteException e) {
                            Log.w(TAG, "Failed to send response to IEM.");
                        }
                    }
                    break;
            }
        }

        /**
         * The main method for inspecting the intent.
         * @param data The data bundle received from IEM.
         * @return The data bundle which should be returned to IEM. Remember that we can modify the
         * intent and the receiver if we want.
         */
        private Bundle checkIntent(Bundle data) {
            switch (data.getInt("intentType", -1)) {
                case TYPE_ACTIVITY:
                    // Handle activity intents here!
                    break;
                case TYPE_BROADCAST:
                    // Handle broadcast intents here!
                    break;
                case TYPE_SERVICE:
                    // Handle service intents here!
                    break;
            }
            return data;
        }
    }

    @Override
    public IBinder onBind(Intent intent) {
        Log.i(TAG, "Received bind request.");
        // Always make sure the caller is system
        if (Binder.getCallingUid() < 10000) return mMessenger.getBinder();
        return null;
    }
}
```

This is only a template so it doesn't do anything interesting. Once you've implemented your user firewall service, make sure to add it to your app's manifest:

```
#!xml

<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myfirstuserfirewall">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

        <service android:name=".FirewallService"
            android:exported="true" />

    </application>

</manifest>
```

Installing Your User Firewall
-----------------------------

Once you've compiled and installed your user firewall onto an Android device with IEM, you next needs to configure IEM to use it. First, create a `uf.config` file containing the name of your IEM service component. In the template code above, it's `com.example.myfirstuserfirewall/.FirewallService`. Next push that file onto the device with `adb push uf.config /sdcard/uf.config`. Now that the config file is on the device, we have to get it into the directory which controls IEM. This requires superuser privilege:

```
> adb shell
shell@hammerhead:/ $ su
shell@hammerhead:/ # cp /sdcard/uf.config /data/system/ifw/uf.config
shell@hammerhead:/ # chmod 644 /data/system/ifw/uf.config
shell@hammerhead:/ # exit
shell@hammerhead:/ $ exit
> adb reboot
```

After the device has rebooted, your user firewall should now be the system's intent firewall.