So I ran into an issue with electron. When I had my Windows laptop, I was able to get electron to display two separate windows each on its own monitor. When I tried to replicate this with the Raspberry Pi, I had zero luck moving the windows around, nobody on the internet was any help, and ChatGPT was pretty lost too. I eventually figured out that the problem wasn't really electron's fault, but it had something to do with the graphics drivers or something (I still don't understand). Anyways, here's how to fix it.

In your terminal, run the command:
```
sudo raspi-config
```

This will open up a settings menu. Use your arrow keys to navigate to 
> Advanced Options
