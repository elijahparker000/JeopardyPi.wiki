I plugged my Raspi into a TV to see how the GUI looked on a bigger screen which worked great, but when I went back to my monitor I noticed that there was a thick black bar on the left side of the screen even though the taskbar reached all the way to the left edge of the monitor. To fix this I ran the following. 

`mv ~/.config/lxpanel ~/.config/lxpanel_backup`

And then I restarted the Raspi. I think this forces it to regenerate this config file for the taskbar which fixed the issue.
