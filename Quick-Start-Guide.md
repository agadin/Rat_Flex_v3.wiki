## Quick Start
This guide is meant to be an overview of how to use the device, for more detailed instruction please see the [Device Protocol Page]().
### 1. Development workflow (contributors & power users)

```bash
# Clone and enter repo
git clone https://github.com/agadin/Rat_Flex_v3.git
cd Rat_Flex_v3

# Activate packaged virtual‑env (base) then install deps if needed
source base/bin/activate
pip install -r requirements.txt           # first time or after updates

# Run the interactive GUI in one terminal
python main.py

# In a second terminal run scripted protocols
python protocol_runner.py --protocol example_protocol.txt
```

> **Why two terminals?** Keeping `main.py` (GUI) and `protocol_runner.py` in separate shells isolates logs and makes debugging easier during development.

### 2. End‑user workflow (lab desktop/Raspberry Pi)

1. Double‑click the **RATFLEX** app icon on the desktop.
2. Click **Execute** when prompted.
3. The application launches full‑screen with the Home dashboard.

No command line required.

---

## Device Usage Guide&#x20;

A step‑by‑step, image‑rich tutorial is available in the [Device Usage wiki page](https://github.com/agadin/Rat_Flex_v3/wiki/Device-Usage). Below is the condensed flow:

1. **Select or create a protocol**
   • Use the drop‑down to pick a `.txt` protocol that was scanned at boot from the `protocols/` folder.
   • Need a new sequence? Follow the [Protocol guide](https://github.com/agadin/Rat_Flex_v3/wiki/Protocols) to hand‑edit a file (or, soon, generate one with the visual *Protocol Builder*).

2. **Calibrate**
   Click **Calibrate** and follow on‑screen prompts. Calibration derives the step‑to‑angle ratio and zeros the load‑cell.

3. **Enter metadata**
   Fill in **Animal ID** plus up to four optional variables (e.g., weight, treatment group) in the left‑hand panel.

4. **Run**
   Click **Run**. Progress bars, live plots, and a scrolling log appear on the right. Data and logs save automatically to `data/YYYY‑MM‑DD/ANIMAL_ID/`.

```markdown
![Rat Flex Home UI](img/homeui.png)
```

---