Make sure you have the base skin installed.

1. Find where your skins are installed. If you haven't changed where your Rainmeter skins are installed, most likely they live under `~\Documents\Rainmeter\Skins`. I will be referring to this path as `$SkinsPath` from now on.
2. In the cloned repo, navigate to `CakeOS`.
3. Copy the addon(s) you want to `$SkinsPath\CakeOS`.
4. Append this code to your `$SkinsPath\CakeOS\@Resources\Styles.inc`:
```ini
; ----------------------------------------- System Monitor

[MonitorString]
InlineSetting =Face    | #Font2#
InlineSetting2=Size    | (#S#*16)
Antialias  =1
```
5. Open the Rainmeter manage window, and click `Refresh all`.
6. Load the addon(s).