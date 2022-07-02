## How to get your Gamepad's Unique Extension Triggers
This extension works differently than a lot of other extensions out there, because it dynamically creates triggers based off of what gamepad is plugged in! To view these extensions, go to your transmitter.

![gamepad triggers table](https://i.imgur.com/eR5zfCg.gif)

When you connect your transmitter, and connected + press a button on your gamepad, a table of entries is generated for each button and analog stick present on your device. Try clicking some buttons, you'll see their names and values light up!

To use your gamepad within Lioranboard 2, Create a button with an extension trigger that looks like this:
![gamepad trigger in lb](https://i.imgur.com/fRQmqtc.png)

`GAMEPAD` - Suffix to all "Gamepad Triggers" extension triggers.<br>
`{inputname}` - The input's generated name shown in the transmitter<br>
`{action}` - The action you wish to capture. Check below for the types of actions you can set for buttons and analog sticks!<br>

## Extension Trigger Types & Pull Data

### Buttons

For the "Buttons" Category actions, you have **PRESS**, and **RELEASE**.

#### PRESS
the "Press" action fires whenever the button's value goes above zero. this counts as a press, so if "PRESS" is appended after your extension trigger's button name, the LB button will fire on button press.

Example extension trigger: `GAMEPAD DPAD_UP PRESS` fires the LB button when the d-pad up button is pressed.

#### RELEASE
The "RELEASE" action fires whenever the button's value sets back to zero. This counts as a release of the button, so if "RELEASE" is appended after your extension trigger's button name, the LB button will fire on button release.

Example extension trigger: `GAMEPAD FACE_3 RELEASE` fires the LB button when the face_3 (x button for me) button is released.

### Button Trigger Pull Data
the "PRESS" and "RELEASE" extension trigger actions, when applied, send over an object of data everytime its fired. to access this data, put a `Trigger Pull Data` command in your LB button. This will retrieve the object.

|Object Key| Type | Description |
|---|---|---|
|name| __string__ | A string containing the name of the button|
|value|__number__| A number containing the value of the button at the time the extension trigger was fired. This isn't relevant for digital buttons, but moreso analog buttons like left and right triggers with pressure sensitivity. ( ⚠ NOT SUPPORTED ATM)|
|time| __number__ | A `DOMHighResTimeStamp` representing when the button was updated in accordance to connection time|
|pressed| __number__ | If the button is pressed or not. 1 for pressed, 0 for not.|
|controllerIndex| __number__ | The button's controller index. Multiple controllers are not supported at the moment.|
|trigger_type| __number__ | The number of the trigger type that gets returned.|


### Analog Sticks