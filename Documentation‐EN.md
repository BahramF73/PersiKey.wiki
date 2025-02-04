# 🔧 Installation
## Step 1:  
Make sure you have the following dependencies installed:  
```bash
sudo dnf install xclip xdotool python3-pyperclip
```
## Step 2:
If you're using **"GTK"** based distros run this:
```bash
sudo dnf install autokey-gtk  
```
### or  
  
If you're using **"QT"** based distros run this:
```bash
sudo dnf install autokey-qt
```
## Step 3:
Download "PersiKey.py" script and copy script that is inside it  
**or**  
run this code that will download script and copy script automatically:
```bash
git clone https://github.com/BahramF73/PersiKey.git && cd PersiKey && xclip -sel c < PersiKey.py
``` 
## Step 4:
Run AutoKey app and create new script and paste script inside it. Then set your prefered shortcut to the script.
## Step 5:
Select text you want to convert, then press the shortcut and the text will easily convert.

## You can skip steps 3 and 4 and instead use this script to download and copy script directly to AutoKey directory:
```bash
git clone https://github.com/BahramF73/PersiKey.git && cd PersiKey && cp -f PersiKey.py "$HOME/.config/autokey/data/My Phrases/"
```
