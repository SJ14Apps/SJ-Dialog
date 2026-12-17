# BasicDialog Documentation
Create dialog example
```java
BasicDialog dialog = new BasicDialog();
dialog.Builder(context)
	.setTitle("Title")
  	.setLeftButtonText("button1")
  	.setRightButtonText("button2")
  	.onButtonClick(() -> {
		// Do something
	})
       	.show();
```
![BasicDialog example](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/BasicDialog%20example%201.png)
## Builder
Apply the default theme to a dialog
```java
dialog.Builder(context)
```
![BasicDialog day-night](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/BasicDialog%20day-night.png)

Apply the app theme to a dialog **(only works with material3 theme)**
```java
dialog.Builder(context,true)
```
![BasicDialog day-night theme](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/BasicDialog%20day-night.gif)

Apply the custom theme to a dialog **(only works with material3 theme)**
```java
dialog.Builder(context,theme)
```
## Old Dialog theme
By default dialog colors will be set to material3 dynamic colors. With this method you can set the dialog color for the background and buttons to the older non-dynamic colors
```java
dialog.setOldTheme();
```
![BasicDialog oldTheme](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/BasicDialog%20oldTheme.png)
## DialogPreset
With **DialogPreset**, you can create customized dialogs with consistent customizations. Simply create a DialogPreset and implement it across all dialogs that you want to have that customizations.
### Creating a DialogPreset
```java
DialogPreset<BasicDialog> preset = dialog -> {
    // add customization here  
};
```
#### Example 
```java
DialogPreset<BasicDialog> preset = dialog -> {
    dialog.setDialogBackgroundResource(background)
        .setTextColor(textColor)
        .setButtonsColor(btnColor);
};
```
### Apply presets to a dialog
```java
dialog.setPresets(preset);
```
It's recommended to apply the presets first before modifying any other properties
#### Example
```java
dialog.Builder(context,true)
    .setPresets(preset)
    .setTitle("Title")
    .setMessage("Message")
    ...
```
## Add onClick Listener
onClickListener for right button. The left button is for dismissing dialog
```java
dialog.onButtonClick(new DialogButtonEvent() {
	@Override
      	public void onButtonClick() {
      		// Do something
      	}
});

//or

dialog.onButtonClick(() -> {
	// Do something
});
```
onClickListener for left and right button
```java
dialog.onButtonClick(new DialogButtonEvents() {
	@Override
       	public void onLeftButtonClick() {
       		// Do something
       	}

     	@Override
      	public void onRightButtonClick() {
       		// Do something
      	}
});
```
## Add onShowListener
```java
dialog.onShowListener(dialogInterface -> {
    // Do something
});
```
## Add onDismissListener
```java
dialog.onDismissListener(dialogInterface -> {
    // Do something
});
```
## Apply Insets
supported values: `INSETS_LEFT`, `INSETS_RIGHT`, `INSETS_BOTTOM`, `INSETS_HORIZONTAL`, `INSETS_ALL` or `INSETS_NONE`.
```java
dialog.applyInsets(INSETS_HORIZONTAL);
```
You can combine multiple values with bitwise-OR ( | ) operator
```java
dialog.applyInsets(INSETS_LEFT | INSETS_RIGHT);
```
## Styling & Theme Attributes
You can customize dialog defaults globally in your app theme using `sjDialogStyle`:

```xml
<style name="Theme.MyApp" parent="Theme.Material3.DayNight">
    <item name="sjDialogStyle">@style/MySJDialogStyle</item>
</style>

<style name="MySJDialogStyle" parent="Style.SJDialog">
    <item name="sjDialogMaxWidth">500dp</item>
    <item name="sjDialogBlurBehind">true</item>
    <item name="sjDialogExpressiveButtons">true</item>
    <item name="sjDialogBackgroundColor">@color/my_dialog_bg</item>
    <item name="sjDialogTextColor">@color/my_text_color</item>
    <item name="sjDialogButtonsColor">@color/my_btn_color</item>
</style>
```

| Attribute | Format | Description |
| --- | --- | --- |
| `sjDialogMaxWidth` | `dimension` | Maximum dialog width (default `600dp`) |
| `sjDialogTitleAlignment` | `left \| right \| center` | Title text alignment |
| `sjDialogMessageAlignment` | `left \| right \| center` | Message text alignment |
| `sjDialogSwipeToDismiss` | `boolean` | Enable/disable swipe down to dismiss (default `true`) |
| `sjDialogApplyInsets` | `boolean` | Apply system window insets (default `true`) |
| `sjDialogBlurBehind` | `boolean` | Enable/disable background blur behind the dialog (default `false`) |
| `sjDialogAnimations` | `reference` | Window animation style resource |
| `sjDialogBackground` | `reference` | Drawable resource for the dialog background |
| `sjDialogBackgroundColor` | `color` | Tint color for the dialog background |
| `sjDialogTextColor` | `color` | Text color for both title and message |
| `sjDialogTitleTextColor` | `color` | Text color for the title |
| `sjDialogMessageTextColor` | `color` | Text color for the message |
| `sjDialogButtonsBackground` | `reference` | Background drawable for all buttons |
| `sjDialogLeftButtonBackground` | `reference` | Background drawable for the left button |
| `sjDialogRightButtonBackground` | `reference` | Background drawable for the right button |
| `sjDialogButtonsColor` | `color` | Background tint color for all buttons |
| `sjDialogLeftButtonColor` | `color` | Background tint color for the left button |
| `sjDialogRightButtonColor` | `color` | Background tint color for the right button |
| `sjDialogButtonsTextColor` | `color` | Text color for all buttons |
| `sjDialogLeftButtonTextColor` | `color` | Text color for the left button |
| `sjDialogRightButtonTextColor` | `color` | Text color for the right button |
| `sjDialogExpressiveButtons` | `boolean` | Use Material 3 Expressive buttons (default `true`) |

## Material 3 Expressive Buttons
Dialogs use Material 3 Expressive buttons by default (`true`) while keeping the original compact button sizing. You can switch back to standard buttons either in your style or in code:

```xml
<item name="sjDialogExpressiveButtons">false</item>
```
```java
dialog.setExpressiveButtons(false);
```

## Blur Behind
You can blur the content behind the dialog on Android 12+ (API 31+) using `sjDialogBlurBehind` or `blurBehind(true)`:

```java
dialog.blurBehind(true);
```

> [!NOTE]
> Window blur availability depends on the device's hardware and system configuration. On Android, blur-behind effects may be automatically disabled by the system when Battery Saver mode is active, when window blurs are turned off in settings, or on devices whose hardware does not support window blurs.

## All BasicDialog Methods
```java
//Create dialog
dialog.Builder(context);

//Usin the old dialog theme
dialog.setOldTheme();

//Set title
dialog.setTitle("Title");
//Set message
dialog.setMessage("Message");
//Set title text alignment
dialog.setTitleAlignment(TextAlignment);
//Set message text alignment
dialog.setMessageAlignment(TextAlignment);
//Set left button text
dialog.setLeftButtonText("Text");
//Set right button text
dialog.setRightButtonText("Text");

//Set text color
dialog.setTextColor(color);
//Set title text color
dialog.setTitleTextColor(color);
//Set message text color
dialog.setMessageTextColor(color);

//Set buttons color
dialog.setButtonsColor(color);
//Set left button color
dialog.setLeftButtonColor(color);
//Set right button color
dialog.setRightButtonColor(color);

//Set buttons text color
dialog.setButtonsTextColor(color);
//Set text color for left button
dialog.setLeftButtonTextColor(color);
//Set text color for right button
dialog.setRightButtonTextColor(color);

//Set buttons background resource
dialog.setButtonsBackgroundResource(drawable);
//Set left button background resource
dialog.setLeftButtonBackgroundResource(drawable);
//Set right button background resource
dialog.setRightButtonBackgroundResource(drawable);

//Set dialog color
dialog.setDialogBackgroundColor(color);
//Set dialog background resource
dialog.setDialogBackgroundResource(drawable);

//Set maximum dialog width. Default is 600dp
dialog.setMaxDialogWidth(width);
        
//Get maximum dialog width
int dialogWidth = dialog.getMaxDialogWidth();
        
//Get left button
Button leftButton = dialog.getLeftButton();
//Get right button
Button rightButton = dialog.getRightButton();

//Set dialog animations
dialog.setDialogAnimations(styleRes);

//Enable or disable Material 3 Expressive buttons (default true)
dialog.setExpressiveButtons(boolean);

//Blur behind the dialog (Android 12+, depends on device configuration)
dialog.blurBehind(boolean);

//Enable or disable swipe down to dismiss dialog. 
//By default is set to true
dialog.swipeToDismiss(boolean);

//Set dialog onTouchListener.
//This method will overide swipe down to dismiss action
dialog.setOnTouchListener(onTouchListener);

//Apply insets (INSETS_LEFT, INSETS_RIGHT, INSETS_BOTTOM, INSETS_HORIZONTAL, INSETS_ALL or INSETS_NONE)
dialog.applyInsets(insets);

//Shew dialog
dialog.show();
//Dismiss dialog
dialog.dismiss();
```
