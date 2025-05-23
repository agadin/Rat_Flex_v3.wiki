## ❗ Error: Desktop Shortcut Deleted

If your **RATFLEX** desktop shortcut has been accidentally deleted or lost, follow the steps below to **recreate it**:

---

### 🛠️ Step 1: Create the Shortcut File

Open a terminal and run:

```bash
nano ~/Desktop/ratflex.desktop
```

This opens a new file on your Desktop where we’ll define the shortcut.

---

### ✏️ Step 2: Add the Following Content

Paste the following lines into the file:

```ini
[Desktop Entry]
Name=RATFLEx
Comment=Start RATFLEx Application
Exec=lxterminal --working-directory=/home/ratflex/Rat_Flex_v3/ratflex --command="bash -c 'source base/bin/activate && python protocol_runner.py && python main.py; exec bash'"
Icon=/home/ratflex/Rat_Flex_v3/ratfav.png
Terminal=true
Type=Application
Categories=Utility;
```

---

### 🔓 Step 3: Make the Shortcut Executable

After saving the file (`Ctrl+O`, `Enter`, then `Ctrl+X`), make it executable by running:

```bash
chmod +x ~/Desktop/ratflex.desktop
```

---

### 🚀 Step 4: Launch the App

Your shortcut should now reappear on the Desktop. Double-click it to:

* Launch a terminal
* Activate your Python environment
* Run the `main.py` script from your `Rat_Flex_v3` directory
