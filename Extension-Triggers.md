## How to get your Gamepad's Unique Extension Triggers
This extension works differently than a lot of other extensions out there, because it dynamically creates triggers based off of what gamepad is plugged in! To view these extensions, go to your transmitter.

![gamepad triggers table](https://i.imgur.com/eR5zfCg.gif)

When you connect your transmitter, and connected + press a button on your gamepad, a table of entries is generated for each button and analog stick present on your device. Try clicking some buttons, you'll see their names and values light up!

To use your gamepad within Lioranboard 2, Create a button with an extension trigger that looks like this:
![gamepad trigger in lb](https://i.imgur.com/fRQmqtc.png)

`GAMEPAD` - Suffix to all "Gamepad Triggers" extension triggers.<br>
`{inputname}` - The input's generated name shown in the transmitter<br>
`{action}` - The action you wish to capture. Check below for the types of actions you can set for buttons and analog sticks!<br>

