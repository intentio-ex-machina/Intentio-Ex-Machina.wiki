Parsing IEM Messages
====================

IEM forwards intents to the user firewall as binder messages. The `Message` object contains a data `Bundle` which can be retreived via the `getData()` method. Since IEM is still in early development, the exact contents of the data bundle varies depending on the type of intent and some useful variables are missing. The following sections cover how to parse it.

Intent Type
-----------

Since the data bundle has different contents depending on if the intent is for an activity, service, or broadcast, the intent type should be checked first:

```
#!java

Bundle data = msg.getData();
int type = data.getInt("intentType", -1);
if (type == 0) {
    // It's an activity intent
}
if (type == 1) {
    // It's a broadcast intent
}
if (type == 2) {
    // It's a service intent
}
```

Once you know what the intent is for you can begin to parse it. Remember that while you can fetch all the values of the data bundle, modifying any of the sender information will cause IEM to reject your response. Only the intent and receiver information can be modified.

Activity Intent
---------------

These are the objects contained in an activity bundle:

```
#!java

Binder caller         = data.getBinder("caller");
String callerPackage  = data.getString("callingPackage");
Intent intent         = data.getParcelable("intent");
String resolvedType   = data.getString("resolvedType");
Binder resultCallback = data.getBinder("resultTo");
String resultWho      = data.getString("resultWho");
int requestCode       = data.getInt("requestCode");
int flags             = data.getInt("startFlags");
Bundle options        = data.getBundle("options");
int userId            = data.getInt("userId");
```

Broadcast Intent
---------------

These are the objects contained in an broadcast bundle:

```
#!java

Binder caller             = data.getBinder("caller");
Intent intent             = data.getParcelable("intent");
String resolvedType       = data.getString("resolvedType");
Binder resultCallback     = data.getBinder("resultTo");
int resultCode            = data.getInt("resultCode");
String resultData         = data.getString("resultData");
Bundle map                = data.getBundle("map");
String requiredPermission = data.getString("requiredPermission");
Int appOp                 = data.getInt("appOp");
boolean serialized        = data.getBoolean("serialized");
boolean sticky            = data.getBoolean("sticky");
int userId                = data.getInt("userId");
```

Service Intent
---------------

These are the objects contained in an service bundle:

```
#!java

Binder caller        = data.getBinder("caller");
String callerPackage = data.getString("callingPackage");
int callerUid        = data.getInt("callerUid");
int callerPid        = data.getInt("callerPid");
Binder token         = data.getBinder("token");
Intent intent        = data.getParcelable("intent");
String resolvedType  = data.getString("resolvedType");
Binder connection    = data.getBinder("connection");
int flags            = data.getInt("flags");
int userId           = data.getInt("userId");
```