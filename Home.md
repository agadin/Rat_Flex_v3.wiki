<html><head></head><body><h1>Welcome to the <strong>Rat Flex</strong> Wiki</h1>
<blockquote>
<p><strong>Rat Flex</strong> (RATFLEX) is an open‑source platform for in‑vivo joint‑mechanics testing in small animals. This wiki is your deep‑dive manual—covering hardware assembly, software usage, protocol design, and troubleshooting.</p>
</blockquote>
<hr>
<h2>🚀 Quick Links</h2>

🌐 Section | 📄 Page
-- | --
Get Started | Getting Started
Hardware Build | Hardware Build Guide
Software Setup | Software Installation
Protocols | Protocol Builder & Library
Calibration & Validation | Calibration and Validation
Troubleshooting | Troubleshooting
Roadmap / TODO | TODO


<hr>
<h2>📚 About Rat Flex</h2>
<p>Rat Flex integrates:</p>
<ul>
<li>
<p><strong>Modular hardware</strong> – 3‑D‑printed fixtures and a high‑torque stepper actuator for sub‑degree joint rotation.</p>
</li>
<li>
<p><strong>Python GUI</strong> – Real‑time plotting, data logging, and protocol control.</p>
</li>
<li>
<p><strong>Scriptable workflows</strong> – Text‑based protocols or a forthcoming visual <em>Protocol Builder</em>.</p>
</li>
</ul>
<p>Originally built in the Lake Lab (Washington University in St Louis), Rat Flex is actively used to investigate musculoskeletal injury and rehabilitation in rodent models.</p>
<hr>
<h2>🛠️ How to Use This Wiki</h2>
<ol>
<li>
<p><strong>Follow the numbered sidebar</strong> – Pages are ordered from setup → testing → advanced customisation.</p>
</li>
<li>
<p><strong>Copy‑paste code blocks</strong> – Bash/Python snippets are ready to run on your Raspberry Pi or desktop.</p>
</li>
<li>
<p><strong>Check the Troubleshooting page first</strong> – Most startup issues are solved there.</p>
</li>
<li>
<p><strong>Contribute</strong> – See <em>Contributing</em> for style guidelines; PRs welcome!</p>
</li>
</ol>
<hr>
<h2>🔍 Typical Workflow</h2>
<ol>
<li>
<p><strong>Hardware setup</strong> – Print parts or order the kit, mount on an optical breadboard, and connect the load‑cell.</p>
</li>
<li>
<p><strong>Software install</strong> – Clone the repo, activate the packaged <code inline="">base/</code> virtualenv, and install Python deps.</p>
</li>
<li>
<p><strong>Calibrate</strong> – Click <em>Calibrate</em> in the GUI to derive step‑to‑angle ratio and zero the load‑cell.</p>
</li>
<li>
<p><strong>Select a protocol</strong> – Choose from the drop‑down or place a <code inline="">.txt</code> file in the <code inline="">protocols/</code> folder.</p>
</li>
<li>
<p><strong>Run &amp; log</strong> – Hit <em>Run</em>; data stream to CSV + Redis in <code inline="">data/YYYY‑MM‑DD</code>.</p>
</li>
<li>
<p><strong>Analyse</strong> – Import CSV into Python/R/MATLAB for post‑processing.</p>
</li>
</ol>
<hr>
<h2>🙋‍♀️ Need Help?</h2>
<ul>
<li>
<p><strong>Bug or feature request?</strong> Open an Issue in the <a href="https://github.com/agadin/Rat_Flex_v3/issues">main repository</a>.</p>
</li>
<li>
<p><strong>Stuck?</strong> Check the <a href="https://chatgpt.com/c/Troubleshooting">Troubleshooting</a> page or email <em>ratflex‑**********<a href="mailto:support@wustl.edu">support@wustl.edu</a></em>.</p>
</li>
</ul>
<hr>
<h3>Citation</h3>
<p>Please cite the bioRxiv preprint if Rat Flex supported your research:</p>
<blockquote>
<p>Gadin A., Lake S.P.&nbsp;(2025)&nbsp;Rat Flex: An open‑source platform for in‑vivo rodent joint‑mechanics testing. <em>bioRxiv</em>, <a href="https://doi.org/10.1101/2025.04.04.089215">https://doi.org/10.1101/2025.04.04.089215</a></p>
</blockquote>
<hr>
<p><em>This wiki is maintained by the Soft Tissue Labatory. Contributions are encouraged!</em></p></body></html># Welcome to the **Rat Flex** Wiki

> **Rat Flex** (RATFLEX) is an open‑source platform for in‑vivo joint‑mechanics testing in small animals. This wiki is your deep‑dive manual—covering hardware assembly, software usage, protocol design, and troubleshooting.

---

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