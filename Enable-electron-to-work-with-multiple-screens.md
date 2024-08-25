So I ran into an issue with electron. When I had my Windows laptop, I was able to get electron to display two separate windows each on its own monitor. When I tried to replicate this with the Raspberry Pi, I had zero luck moving the windows around, nobody on the internet was any help, and ChatGPT was pretty lost too. I eventually figured out that the problem wasn't really electron's fault, but it had something to do with the graphics drivers or something (I still don't understand). Anyways, here's how to fix it.

In your terminal, run the command:
```
sudo raspi-config
```

This will open up a settings menu. Use your arrow keys to navigate to "6 Advanced Options" and press Enter. Next, navigate to "A6 Wayland" and press Enter. Now navigate to "W1 X11" and press Enter. This makes sure that we're using the X11 backend and not the Wayfire or Labwc ones. Once you've selected the X11 backend, you can navigate to the bottom and select the Finish button. It should prompt you to restart your Raspi. Go ahead and restart. Once you've booted back up you should be able to run the app from the two_screens branch of the repo and see the GUI show up on two different monitors. Also, it should work fine with only one monitor connected as well, but another screen of some kind will probably make development easier as we move forward.