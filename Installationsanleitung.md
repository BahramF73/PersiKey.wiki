# 🔧 Installationsanleitung  

## Schritt 1: Abhängigkeiten installieren  
Stellen Sie sicher, dass die folgenden Abhängigkeiten installiert sind:  
```bash
sudo dnf install xclip xdotool python3-pyperclip git
```  

## Schritt 2: AutoKey installieren  
- Wenn Sie eine **GTK-basierte** Desktop-Umgebung verwenden, führen Sie aus:  
  ```bash
  sudo dnf install autokey-gtk  
  ```  
- Wenn Sie eine **QT-basierte** Desktop-Umgebung verwenden, führen Sie aus:  
  ```bash
  sudo dnf install autokey-qt  
  ```  

## Schritt 3: Skript herunterladen und kopieren  
Führen Sie den folgenden Befehl aus, um das Skript herunterzuladen und `PersiKey.py` in das AutoKey-Verzeichnis zu kopieren:  
```bash
git clone https://github.com/BahramF73/PersiKey.git && cd PersiKey && cp -f PersiKey.py "$HOME/.config/autokey/data/My Phrases/"
```  

## Schritt 4: Tastenkombination einrichten  
Öffnen Sie die AutoKey-Anwendung und weisen Sie `PersiKey.py` eine bevorzugte Tastenkombination zu.  

## Schritt 5: PersiKey verwenden  
1. Wählen Sie den Text aus, den Sie konvertieren möchten.  
2. Drücken Sie die zugewiesene Tastenkombination.  
3. Der ausgewählte Text wird sofort konvertiert.  