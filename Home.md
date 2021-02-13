## MySettingsScreen

The settings activity that you can create with _MySetttingsScreen_ library  
consists of different *Settings Tiles*, which are divided into 3 groups.  
### Tiles Groups  
* _Stateless Tiles_ - Provide simple interactions with the user, without saving any options data.  
* _Stateful Tiles_ - Provide the settings to the user, while saving the selection as _Shared Preferences_.  
* _Divider Tiles_ - A visual separation between the different tiles of your screen.  

By combining tiles from each group to your settings screen, you can create a powerful yet simple  
settings activity with just a few lines of code.  
<br/>
### Tiles Types  
* Stateless Tiles  
  *  `TitleTile` - A basic title with a title, subtitle, and an icon
  *  `ButtonTile` - Responsive tile by an optional callback
  *  `InnerPageTile` - Group of tiles inside another page of settings

* Stateful Tiles
  *  `ToggleTile` - Checkbox or Switch settings components
  *  `RadioTile` - for Dropdown Radio or Radio Dialog settings component
  *  `MultiChoiceTile` - Multi choice dialog settings component
  *  `SeekbarTile` - Selecting a value in a given range
  *  `EditTextTile` - Edit Text Dialog settings component
  *  `Time PickerTile` - Selecting time via clock TimePicker dialog

* Divider Tiles  
  *  `DeviderTile` - Provides a visual separation between tiles

In [this example](https://github.com/Idan503/MySettingsScreen/wiki/All-Tiles-Usage-Example) we will apply all different types of tiles into a single settings activity.

