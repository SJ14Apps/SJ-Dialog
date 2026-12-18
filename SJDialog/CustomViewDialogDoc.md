# CustomViewDialog Documentation
## Examples
#### Add button example
```java
Button button1 = new Button(this);
button1.setText("Button");

CustomViewDialog customViewDialog = new CustomViewDialog();
customViewDialog.Builder(this)
	.setTitle("Title")
       	.addCustomView(button1)
        .show();
```
![CustomViewDialog example 1](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20example%201.png)
#### Add EditText example
```java
EditText editText = new EditText(this);
editText.setHint("add text");

CustomViewDialog customViewDialog = new CustomViewDialog();
customViewDialog.Builder(this)
	.setTitle("Title")
	.dialogWithTwoButtons()
       	.addCustomView(editText)
       	.onButtonClick(() -> {
        	String text = editText.getText().toString();
                // Do something
      	})
       	.show();
```
![CustomViewDialog example 2](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20example%202.png)
#### Add custom xml layout example
```java
View view = LayoutInflater.from(this).inflate(R.layout.custon_layout,null);

CustomViewDialog customViewDialog = new CustomViewDialog();
customViewDialog.Builder(this)
	.setTitle("Title")
	.dialogWithTwoButtons()
       	.addCustomView(view)
        .show();

```
![CustomViewDialog example 3](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20example%203.png)
## Builder
Apply the default theme to a dialog
```java
customViewDialog.Builder(context)
```
![CustomViewDialog day-night](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20day-night.png)

Apply the app theme to a dialog **(only works with material3 theme)**
```java
customViewDialog.Builder(context,true)
```
![CustomViewDialog day-night theme](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20day-night.gif)

Apply the custom theme to a dialog **(only works with material3 theme)**
```java
customViewDialog.Builder(context,theme)
```
## Dialog with two buttons
```java
customViewDialog.dialogWithTwoButtons();
```
## Old Dialog theme
By default dialog colors will be set to material3 dynamic colors. With this method you can set the dialog color for the background and buttons to the older non-dynamic colors
```java
customViewDialog.setOldTheme();
```
![CustomViewDialog oldTheme](https://raw.githubusercontent.com/SJ14Apps/SJ-Dialog/master/SJDialog/images/CustomViewDialog%20oldTheme.png)
## DialogPreset
With **DialogPreset**, you can create customized dialogs with consistent customizations. Simply create a DialogPreset and implement it across all dialogs that you want to have that customizations.
### Creating a DialogPreset
```java
DialogPreset<CustomViewDialog> preset = dialog -> {
    // add customization here  
};
```
#### Example
```java
DialogPreset<CustomViewDialog> preset = dialog -> {
    dialog.dialogWithTwoButtons()
        .setDialogBackgroundResource(background)
        .setTextColor(textColor)
        .setButtonsColor(btnColor);
};
```
### Apply presets to a dialog
```java
customViewDialog.setPresets(preset);
```
It's recommended to apply the presets first before modifying any other properties.
If you want to use [Dialog with two buttons](#dialog-with-two-buttons) and is not specified in the preset, add that before applying the presets
#### Example
```java
customViewDialog.Builder(context,true)
    .dialogWithTwoButtons()
    .setPresets(preset)
    .setTitle("Title")
    .setMessage("Message")
    ...
```
## Add View
```java
customViewDialog.addCustomView(view);
```

## Add onClick Listener
onClickListener for the right button if the dialog has [two buttons](#dialog-with-two-buttons), the left button is for dismissing dialog. If the dialog has only one button, onClickListener will be set to that button.
```java
customViewDialog.onButtonClick(new DialogButtonEvent() {
	@Override
      	public void onButtonClick() {
      		// Do something
      	}
});

//or

customViewDialog.onButtonClick(() -> {
	// Do something
});
```
onClickListener for left and right button (only works when dialog has [two buttons](#dialog-with-two-buttons))
```java
customViewDialog.onButtonClick(new DialogButtonEvents() {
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
customViewDialog.onShowListener(dialogInterface -> {
    // Do something
});
```
## Add onDismissListener
```java
customViewDialog.onDismissListener(dialogInterface -> {
    // Do something
});
```
## Apply Insets
supported values: `INSETS_LEFT`, `INSETS_RIGHT`, `INSETS_BOTTOM`, `INSETS_HORIZONTAL`, `INSETS_ALL` or `INSETS_NONE`.
```java
customViewDialog.applyInsets(INSETS_HORIZONTAL);
```
You can combine multiple values with bitwise-OR ( | ) operator
```java
customViewDialog.applyInsets(INSETS_LEFT | INSETS_RIGHT);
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
| `sjDialogLeftButtonBackground` | `reference` | Background drawable for the left (or single) button |
| `sjDialogRightButtonBackground` | `reference` | Background drawable for the right button |
| `sjDialogButtonsColor` | `color` | Background tint color for all buttons |
| `sjDialogLeftButtonColor` | `color` | Background tint color for the left (or single) button |
| `sjDialogRightButtonColor` | `color` | Background tint color for the right button |
| `sjDialogButtonsTextColor` | `color` | Text color for all buttons |
| `sjDialogLeftButtonTextColor` | `color` | Text color for the left (or single) button |
| `sjDialogRightButtonTextColor` | `color` | Text color for the right button |
| `sjDialogExpressiveButtons` | `boolean` | Use Material 3 Expressive buttons (default `true`) |

## Material 3 Expressive Buttons
Dialogs use Material 3 Expressive buttons by default (`true`) while keeping the original compact button sizing. You can switch back to standard buttons either in your style or in code:

```xml
<item name="sjDialogExpressiveButtons">false</item>
```
```java
customViewDialog.setExpressiveButtons(false);
```

## Blur Behind
You can blur the content behind the dialog on Android 12+ (API 31+) using `sjDialogBlurBehind` or `blurBehind(true)`:

```java
customViewDialog.blurBehind(true);
```

> [!NOTE]
> Window blur availability depends on the device's hardware and system configuration. On Android, blur-behind effects may be automatically disabled by the system when Battery Saver mode is active, when window blurs are turned off in settings, or on devices whose hardware does not support window blurs.

## All CustomViewDialog Methods
```java
//Create dialog
customViewDialog.Builder(context);

//Create dialog width two buttons
customViewDialog.dialogWithTwoButtons();

//Usin the old dialog theme
customViewDialog.setOldTheme();

//Set title
customViewDialog.setTitle("Title");
//Set message
customViewDialog.setMessage("Message");

//Set title text alignment
customViewDialog.setTitleAlignment(TextAlignment);
//Set message text alignment
customViewDialog.setMessageAlignment(TextAlignment);

//Hide title text
customViewDialog.hideTitle();

//Set text color
customViewDialog.setTextColor(color);
//Set title text color
customViewDialog.setTitleTextColor(color);
//Set message text color
customViewDialog.setMessageTextColor(color);

//Set button text (one button dialog)
customViewDialog.setButtonText("Text");
//Set left button text
customViewDialog.setLeftButtonText("Text");
//Set right button text
customViewDialog.setRightButtonText("Text");

//Set buttons color
customViewDialog.setButtonsColor(color);
//Set button color (one button dialog)
customViewDialog.setButtonColor(color);
//Set left button color
customViewDialog.setLeftButtonColor(color);
//Set right button color
customViewDialog.setRightButtonColor(color);

//Set buttons text color
customViewDialog.setButtonsTextColor(color);
//Set text color a button (one button dialog)
customViewDialog.setButtonTextColor(color);
//Set text color for left button
customViewDialog.setLeftButtonTextColor(color);
//Set text color for right button
customViewDialog.setRightButtonTextColor(color);

//Set buttons background resource
customViewDialog.setButtonsBackgroundResource(drawable);
//Set button background resource (one button dialog)
customViewDialog.setButtonBackgroundResource(drawable);
//Set left button background resource
customViewDialog.setLeftButtonBackgroundResource(drawable);
//Set right button background resource
customViewDialog.setRightButtonBackgroundResource(drawable);

//Set dialog color
customViewDialog.setDialogBackgroundColor(color);
//Set dialog background resource
customViewDialog.setDialogBackgroundResource(drawable);

//Add Custom view
customViewDialog.addCustomView(view);

//Set maximum dialog width. Default is 600dp
customViewDialog.setMaxDialogWidth(width);
        
//Get maximum dialog width
int dialogWidth = customViewDialog.getMaxDialogWidth();
        
//Get left button
Button leftButton = customViewDialog.getLeftButton();
//Get right button
Button rightButton = customViewDialog.getRightButton();

//Set dialog animations
customViewDialog.setDialogAnimations(styleRes);

//Enable or disable Material 3 Expressive buttons (default true)
customViewDialog.setExpressiveButtons(boolean);

//Blur behind the dialog (Android 12+, depends on device configuration)
customViewDialog.blurBehind(boolean);

//Enable or disable swipe down to dismiss dialog. 
//By default is set to true
dialog.swipeToDismiss(boolean);

//Set dialog onTouchListener.
//This method will overide swipe down to dismiss action
dialog.setOnTouchListener(onTouchListener);

//Apply insets (INSETS_LEFT, INSETS_RIGHT, INSETS_BOTTOM, INSETS_HORIZONTAL, INSETS_ALL or INSETS_NONE)
customViewDialog.applyInsets(insets);

//Shew dialog
customViewDialog.show();
//Dismiss dialog
customViewDialog.dismiss();
```
