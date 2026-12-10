# Keybinds Configuration

Works on macOS Tahoe 26.5


## Swap Command and Option keys
Copy `com.local.KeyRemapping.plist` to `~/Library/LaunchAgents/com.local.KeyRemapping.plist`

Log out for changes to take place


### Verify file syntax

```
plutil -lint ~/Library/LaunchAgents/com.local.KeyRemapping.plist
```


## Fix "option"(alt) key from creating special characters

Switch keyboard Input Source to Unicode Hex

System Settings > Keyboard

Text Input > Input Sources > Edit

Add "Unicode Hex Input" under "Other" and remove other sources (US)
