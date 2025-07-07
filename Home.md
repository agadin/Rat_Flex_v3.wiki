<html><head></head><body><h1>Welcome to the <strong>Rat Flex</strong> Wiki</h1>
<blockquote>
<p><strong>Rat Flex</strong> (RATFLEX) is an open‑source platform for in‑vivo joint‑mechanics testing in small animals. This wiki is your deep‑dive manual—covering hardware assembly, software usage, protocol design, and troubleshooting.</p>
</blockquote>
<hr>


## 🚀 Quick Links

| 🌐 Section                   | 📄 Page                                                  |
| ---------------------------- | -------------------------------------------------------- |
| **Get Started**              | [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)                       |
| **Hardware Build**           | [[Hardware Build Guide](https://chatgpt.com/c/Hardware-Build-Guide)](Hardware-Build-Guide)             |
| **Software Setup**           | [[Software Installation](https://chatgpt.com/c/Software-Installation)](Software-Installation)           |
| **Protocols**                | [[Protocol Builder & Library](https://chatgpt.com/c/Protocols)](Protocols)                  |
| **Calibration & Validation** | [[Calibration and Validation](https://chatgpt.com/c/Calibration-and-Validation)](Calibration-and-Validation) |
| **[Troubleshooting](https://chatgpt.com/c/Troubleshooting)**          | [Troubleshooting](Troubleshooting)                       |
| **Roadmap / [TODO](https://chatgpt.com/c/TODO)**           | [TODO](TODO)                                             |

---

## 📚 About Rat Flex

Rat Flex integrates:

* **Modular hardware** – 3‑D‑printed fixtures and a high‑torque stepper actuator for sub‑degree joint rotation.
* **Python GUI** – Real‑time plotting, data logging, and protocol control.
* **Scriptable workflows** – Text‑based protocols or a forthcoming visual *Protocol Builder*.

Originally built in the Lake Lab (Washington University in St Louis), Rat Flex is actively used to investigate musculoskeletal injury and rehabilitation in rodent models.

---

## 🛠️ How to Use This Wiki

1. **Follow the numbered sidebar** – Pages are ordered from setup → testing → advanced customisation.
2. **Copy‑paste code blocks** – Bash/Python snippets are ready to run on your Raspberry Pi or desktop.
3. **Check the Troubleshooting page first** – Most startup issues are solved there.
4. **Contribute** – See *Contributing* for style guidelines; PRs welcome!

---

## 🔍 Typical Workflow

1. **Hardware setup** – Print parts or order the kit, mount on an optical breadboard, and connect the load‑cell.
2. **Software install** – Clone the repo, activate the packaged `base/` virtualenv, and install Python deps.
3. **Calibrate** – Click *Calibrate* in the GUI to derive step‑to‑angle ratio and zero the load‑cell.
4. **Select a protocol** – Choose from the drop‑down or place a `.txt` file in the `protocols/` folder.
5. **Run & log** – Hit *Run*; data stream to CSV + Redis in `data/YYYY‑MM‑DD`.
6. **Analyse** – Import CSV into Python/R/MATLAB for post‑processing.

---

## 🙋‍♀️ Need Help?

* **Bug or feature request?** Open an Issue in the [[main repository](https://github.com/agadin/Rat_Flex_v3/issues)](https://github.com/agadin/Rat_Flex_v3/issues).
* **Stuck?** Check the [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting) page or email *ratflex‑\*\*\*\*\*\*\*\*\*\*[[support@wustl.edu](mailto:support@wustl.edu)](mailto:support@wustl.edu)*.

---

### Citation

Please cite the bioRxiv preprint if Rat Flex supported your research:

> Gadin A., Lake S.P. (2025) Rat Flex: An open‑source platform for in‑vivo rodent joint‑mechanics testing. *bioRxiv*, [https://doi.org/10.1101/2025.04.04.089215](https://doi.org/10.1101/2025.04.04.089215)

---

*This wiki is maintained by the Soft Tissue Labatory. Contributions are encouraged!*