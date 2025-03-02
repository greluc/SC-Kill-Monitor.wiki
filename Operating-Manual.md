 Upon starting the application, the StartView will be presented to you as shown in the picture below.
 
![StartView](pictures/StartView.png)
*Picture 1 - StartView*

# Configuring the application

Before you can start a scan of a ``game.log`` file it is necessary to do the following configurations:

- Enter the Star Citizen Player Handle of the killed Player.
- Adjust the interval at which the game.log file is scanned according to your own requirements. The interval is entered in seconds.
- If Star Citizen was not installed in the standard path, the paths for the individual channels must be adjusted in the SettingsView, reachable via Options → Settings.
- The path to a custom log file is meant to be used when you do not want to scan a file live during a play session but want to scan a saved log file in a different place (old logs under ``logbackups`` in the SC directory).

![SettingsView](pictures/SettingsView.png)
*Picture 2 - SettingsView*

# Scanning

After adjusting the configuration, the scan of the game.log file can be started using the green Start Kill Logging button.

The selected file is now scanned for new entries at the set interval. During the first scan, all previous entries are displayed chronologically and then only new entries are added to the list.
At the same time, the kill events found are also written to the bin/logs/kill-events_*.log file so that they are still available after the application has been closed.

![ScanView](pictures/ScanView.png)
*Picture 3 - ScanView*

With the ``Show All Events`` checkbox you can select whether you only want to see events in which other players have committed the kill (unchecked) or every kill event (checked) including suicides, crashes and the like.

The scanning process can be stopped using the red Stop Kill Logging button. The application then returns to the StartView.

# Killer Mode

By activating the CheckBox ``Killer Mode`` in the settings (see picture 2) the application will show you the kills you made additional to your deaths.