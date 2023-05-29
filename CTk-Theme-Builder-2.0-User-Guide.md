
# CTk Theme Builder Overview

### Primary Windows
There are two main windows, the *Control Panel* and the *Preview Panel*. There are a sections in the guide, which cover these panels as well as other dialogues.

![CTkThemeBuilder-about](https://github.com/avalon60/ctk_theme_builder/assets/89534395/50cdd79a-1216-431c-a107-f40c2fe044f6)


The job of the *Control Panel* is to present the controls, giving you the means to create and manage the appearance of your theme. 

The *Preview Panel* appears when a theme has been opened and remains when you switch from one theme to another. Once opened the *Preview Panel* only closes, when you *Quit* via the *Control Panel*.

### Window Positions
Whenever you drag and drop a window, CTk Theme Builder keeps track of where you place it. So for example you may choose to have the *Preview Panel* on the left and the *Control Panel to the right of it*. When you quit the application, it save the settings, and will subsequently restore the window positions when CTk Theme Builder next starts up.

### Copy / Paste
There are various sets of colour tiles, presented by the application. These appear in the control panel as well as the Colour Harmonics Panel (you will learn about this one later). You can copy and paste hex colour codes (#rrggbb), between these. You can even copy hex colour codes based on searches on the Web, and / or by using colour samplers. As long as you have a valid hex colour code in your clipboard, you can paste it onto a colour tile.

### Appearance Modes
If you are sufficiently acquainted with CustomTkinter, you will be aware that the themes designed for CustomTkinter allow you to switch between a Dark Mode and a Light Mode.

When working your themes, you work / see, one appearance mode of a theme, at any given time, but can switch back and forth between the two whenever you wish.

### Concurrency
You can only run once instance of CTk Theme Builder at a time. This is because the *Control Panel* communicates via a fixed socket address (port 5051). If you attempt to run two instances of CTk Theme Builder on the same computer, you will see a timeout message:

![timeout](https://github.com/avalon60/ctk_theme_builder/assets/89534395/9d12b650-8b17-4fe8-b9f0-97bd9d363e5f)

# Menus
As you have undoubtedly noticed, when you launch CTk Theme Builder, the control panel has menu a menu toolbar. This includes a *File* menu as well as a *Tools* menu, as we see here:

![main-menus](https://github.com/avalon60/ctk_theme_builder/assets/89534395/002721c9-422a-430f-98a8-6a7236e8dbfd)

Note that these are presented differently on MacOS.

The options of the File menu, bear a close correspondence to the buttons displayed on the control panel, whereas the Tools options are only available via the menu toolbar.

### The File Menu


![file-menu](https://github.com/avalon60/ctk_theme_builder/assets/89534395/b2ea6c45-568f-4480-84ae-44abeba35635)

When you first start CTk Theme Builder, if you don't have a theme selected, you will find that most of the *File* menu options are disabled. They only become enabled when you start working on a theme.

The options on the *File* menu, have corresponding buttons in the left hand region of the control panel. Please refer to the section on the Control Panel to read about their function.

### Tools Menu

![tools-menu](https://github.com/avalon60/ctk_theme_builder/assets/89534395/b45fa687-47df-4f9d-ad0d-fad08a8231f3)

The *Tools* menu provides access to:

1. User Preferences
2. Colour Harmonics dialogue
3. About (CTk Theme Builder)

The Colour Harmonics option is only enabled, when you start working on a theme.

Each of these options, are covered in their own dedicated section of the guide. 


# Preferences
The Preferences dialogue is accessed via the *Tools->Preferences* menu option.
The preferences screen will appear something like this:

![preferences](https://github.com/avalon60/ctk_theme_builder/assets/89534395/fbe5926c-919c-4d1e-98be-7af54e91a1a8)

For new installations, the Preferences dialogue should be the first Port of call.

### Author
For a new installation the Author defaults to the user id that you are logged in as. You can simply over-type this, to whatever suits. The author is embedded into the JSON, of any theme files that you create.


### Control Panel Theme

For a new installation the Author defaults to the GreyGhost theme. If you are not comfortable with this theme, there are a number to choose from. Please be aware that after saving you preferences, the new theme will not come into effect until you re-launch CTk Theme Builder.

### Appearance Mode

This option allows you to choose the Appearance Mode. This effects the Control Panel's theme appearance. Currently, *Light* and *Dark* modes are supported.
Changing this has an instant effect, once the _Save_ button is pressed. Be aware that the default theme will not appear to change when you switch appearance modes - this is intentional.

### Tooltips
By default tooltips are enabled. The application is quite generous with tooltips and you might find these useful. However, if you wish you can disable these via this option.

### Colour Palette Labels
If you wish to save some real-estate, you can disable colour palette labels.
By default they are enabled, and you should see something similar to what is shown here:  
  
![palette-labels](https://github.com/avalon60/ctk_theme_builder/assets/89534395/f5545f81-c2a0-4b1f-befe-f6b816d37a77)

### Load Last Theme
If enabled, this causes the last theme you were working on to be automatically opened, when you next start CTk Theme Builder.

### Copy / Paste
Most colour tiles in the application provide *Copy & Paste* functions (some only provide *Copy*), via a right-click to the tile. This way you can copy a colour from one tile and paste it to another.

Linux users should be aware that by default the clipboard contents are emptied if the application is closed. However, there are tools, such as *Clipboard Manager*, which can prevent this.

### Single Click Paste
This disabled by default. When enabled, it enabled the single left mouse click to be used to paste colours into a property colour, or palette tile. Be aware that if you enable this, it's all too easy to get mouse-click happy and perform an unintentional paste. If you want to play it safe, use the right click -> context menu to perform a paste operation.

### Adjust Shade Step
This setting allows you to tune the shade step options, which are available when you right click a colour tile. The larger the value chosen, the bigger the colour shade step applied, when the *Lighten Shade/Darken Shade*options are selected.

![shade-steps](https://github.com/avalon60/ctk_theme_builder/assets/89534395/7cc8cfb9-e5c9-4c5b-9b8c-d71541a70224)

*Shade Steps* influence the behaviour demonstrated in the above image.

### Colour Picker
Right clicking a colour tile, on any update-able tile, will cause a floating menu to appear. Included on the menu is a *Colour Picker* option. When selected a pop-up will appear, allowing you to choose, or paste a colour.

![colour-picker](https://github.com/avalon60/ctk_theme_builder/assets/89534395/e5ecbb83-c875-47b7-9320-aedad20d30ef)


When the colour picker appears, the initial colour will automatically reflect the colour of the tile, from which it was invoked.

The appearance of the Colour Picker will vary, depending on your operating system. On Linux you will see the Tkinter, built-in colour picker, whereas for example on Windows, you will see a Windows native colour picker. 
 
### Harmony Shade Step

This setting allows you to tune the behaviour of the colours generated in the Colour Harmonics dialogue. The larger the selected value, the bigger the difference in consecutive shades generated to the right side of the dialogue.

![colour-harmonics](https://github.com/avalon60/ctk_theme_builder/assets/89534395/417e0afe-6d92-4483-96bb-7b8733cc4581)


### Themes Location
The default folder for storing your themes, is the ctk\_theme\_builder/user_themes folder. However you can elect to change this by clicking the Themes Folder icon. This will allow you to navigate to, and select an alternative location.

NOTE: If you change the theme location at any time, you will need manually copy / paste your themes from the old location, as required.


