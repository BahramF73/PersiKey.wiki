# 🔧 Installation Guide
## Step 1: Install Dependencies
Make sure you have the following dependencies installed:  
```bash
sudo dnf install xclip xdotool python3-pyperclip git
```
## Step 2: Install AutoKey
If you're using a **GTK-based** desktop environment, run:
```bash
sudo dnf install autokey-gtk  
```

If you're using a **QT-based** desktop environment, run:
```bash
sudo dnf install autokey-qt
```  
  
## Step 3: Download and Copy the Script
 Run the following command to download the script and place `PersiKey.py` in the AutoKey directory:
 ```bash
 git clone https://github.com/BahramF73/PersiKey.git && cd PersiKey && cp -f PersiKey.py 
 "$HOME/.config/autokey/data/My Phrases/"
``` 
## Step 4: Set Up the Shortcut
Open the AutoKey application and assign a preferred shortcut key to `PersiKey.py`.
## Step 5: Use PersiKey
1. Select the text you want to convert.
2. Press the assigned shortcut key.
3. The selected text will be converted instantly.