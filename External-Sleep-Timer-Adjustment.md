Last updated August 26, 2022

The sleep timer to stop current playback can be incremented by calling the addon from either
favourites.xml or keyboard.xml .  This will increment through the sleep timer settings to 
allow quick adjustment of the timer without going into the autostop addon settings

Here's a favourites example:

![external1](https://user-images.githubusercontent.com/63779136/186966972-b5839469-001d-4b86-a4d0-f5c7520fa5b7.jpg)


A popup notification will appear for 3 seconds to let you know the new sleep timer value.  The sleep timer values are:  0 minutes, 10 minutes, 20 minutes, 30 minutes, 40 minutes, 50 minutes, 60 minutes, 90 minutes, 120 minutes and 180 minutes.  Each time the addon is called externally the value will increment to the next higher value until it reaches 180 minutes.  Then it will reset back to 0.

<br>
<br.
