# Welcome to the KeyDisabled wiki!
This mod consists of a system in which through a configuration file it allows you to **disable** the **keys**, which allows you to limit players with certain keys, example: F1, F3, etc.

_The mod is only needed on the client side._

# Configuration
In order to configure the mod you will first have to find the _keydisabled.json_ file in the _./minecraft/config_ folder.

In it you will find this:
```
{
  "disabledKeys": [],
  "consoleLogs": false
}
```
Within the _disabledKeys_ list you will have to put the **IDs** of the **keys** that you want to disable, and if you want to check when certain keys are disabled you can activate the _consoleLogs_ option, which will allow you to see this in the client console.

When saving the configuration file updates it in real time in the game without needing to restart.

Example:
```
{
  "disabledKeys": [
    "key.keyboard.f1",
    "key.keyboard.f3"
  ],
  "consoleLogs": true
}
```

If you want to know the IDs of the Minecraft keys, you can go [here](https://github.com/BanGameStudios/KeyDisabled/wiki/Keys-IDs).
