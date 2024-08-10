## Install the OS and boot
Download the official [Raspberry Pi Imager](https://raspberrypi.com/software/) for your system. This will allow you to flash the Raspi OS image onto the micro SD card that the Raspi uses. Plug the micro SD card into your computer, open up the imager application, and flash the Raspberry Pi OS (64-bit) to the micro SD card. This will take a few minutes. After it's completed, remove the card, put it in the Pi, connect your keyboard, mouse, and monitor, and finally plug the Pi into the power supply to turn it on. You should see the logo and eventually a desktop.

## Install necessary software
Open up a terminal and type the following commands to make sure things are up to date
```
sudo apt update
```
```
sudo apt upgrade
```

The Pi should come with Python, git, and pip already installed. To verify this, run the following commands. Each one should output the version of that software. If there's some sort of error, you'll need to install it yourself.
```
python3 --version
```
```
git --version
```
```
pip --version
```

Next, we can clone the git repo by running
```
cd ~
```
```
git clone https://github.com/elijahparker000/JeopardyPi.git
```

Next let's install Node.js and npm
```
sudo apt install nodejs
```
```
sudo apt install npm
```
I don't think these packages are necessarily the same versions that we've been using on Windows, and they may not be Long Term Support (LTS) versions, but we can figure that out later. For now, we just need them to install, and the previous commands worked for me.

Next let's install VS Code to make things a bit more familiar.
```
sudo apt install code
```
It's not immediately obvious how to open VS Code, but if you click on the Raspberry Pi icon on the taskbar and then hover over Programming, you should see an option for Visual Studio Code. If you right-click on this, you'll have the option to add it to your desktop so it's easier to find and open. Once you open it, you can navigate to the JeopardyPi folder and do things just like on windows with your VS Code interface and all. There is one more thing we want to do, though.

## Set up a virtual environment
One thing we haven't done yet on Windows (but we still should) is create a virtual environment for our project. I'm not an expert, but virtual environments are generally advised, and the Pi sort of forces us to use one. One big benefit of a virtual environment is how it manages our Python libraries. Normally, when you install a Python library, you're installing it "globally" on your entire computer. So it doesn't matter where you install Pandas, for instance. If you have two project in totally separate directories, they can both access and use Pandas. But what if you have two projects and one needs to use Pandas version 2.2.2 and one needs to use version 2.0.1? Are you going to uninstall and reinstall the correct version every time you need to make a change? Not with virtual environments! Virtual environments allow packages to be installed "locally" within that environment. I think they do other things too, but I'm not a pro. Anyways, here's how to set yours up.

Navigate to the JeopardyPi directory:
```
cd ~/JeopardyPi
```

Create a virtual environment named "venv"
```
python3 -m venv venv
```

Activate your environment:
```
source venv/bin/activate
```

You should now see a little "(venv)" on the far left of your terminal where it's prompting you to enter your next command. That means you're in! Now, you can do all your normal library installations in your local environment.
```
pip install flask
```

At this point, you should be all set to follow the remainder of the instructions on the README. You'll navigate to the jeopardy-electron repo, init npm, install electron, and start the app. You should see the GUI just like before. 

Also, to leave the venv, simply type 
```
deactivate
```
and the "(venv)" indicator should go away. Congrats! You're a Pi pro!