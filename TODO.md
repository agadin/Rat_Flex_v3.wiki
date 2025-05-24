# 📋 Project To-Do List

This page serves as the main tracker for the project. It outlines the planned major releases, key milestones, and tasks. Each item can be checked off as completed. Flair indicators are used to categorize tasks and provide a quick status overview for each release.

## 🟢 Release Status Key
- 🟡 **In Progress**
- ✅ **Done**
- ⏳ **Pending**


---

## 🚀 **Major Release 0.1.0: Initial Prototype** ✅

### Release Status: ✅ Released

**Goal:** Basic calibration, movement with real time data feedback

| Task | Category | Status |
|------|----------|--------|
| [x] ✨ **Feature:** Auto calibration | `Feature` |  ✅ Done |
| [x] ✨ **Feature:** Real time data communication (shared_memory) | `Feature` |  ✅ Done |
| [x] 🎨 **Design:** Simple web UI (protocol select and real time data display) | `Design` | ✅ Done |
| [x] 🔍 **Testing:** Validate angle reliability | `Testing` | ✅ Done |
| [x] 📝 **Documentation:** Create Wiki TODO list | `Docs` | ✅ Done|
| [x] 🔧 **Refactor:** Clean up code in `DRV8825.py` | `Refactor` | ✅ Done |
| [x] 🚀 **Deployment:** Release created | `DevOps` | ✅ Done |

---

## 🌟 **Major Release 0.2.0: Enhanced Features** 🟡

### Release Status: 🟡 **In Progress**

**Goal:** Introduce new features and improvements based on feedback from the initial prototype.

| Task | Category | Status |
|------|----------|--------|
| [x] ✨ **Feature:** Add force calibration | `Feature` | ✅ **Done** |
| [x] ✨ **Feature:** Congruent data save to .csv | `Feature` | ✅ **Done** |
| [x] ✨ **Feature:** Add move till force or angle command | `Feature` | ✅ **Done**  |
| [x] ✨ **Feature:** Add calibrated force to wait | `Feature` | ✅ **Done**  |
| [x] ✨ **Feature:** Real time force viewing when idle | `Feature` | ✅ **Done** |
| [ ] ✨ **Feature:** Add jog mode function | `Feature` | 🟡 **In Progress** |
| [x] ✨ **Feature:** Add user input and corresponding logic command | `Feature` | ✅ **Done**  |
| [x] 📝 **Documentation:** Create wiki on protocol commands and format | `Docs` | ✅ **Done** |
| [x] 🎨 **Design:** Update UI to have real time graphs | `Design` | ✅ **Done** |
| [x] 🎨 **Design:** Boot Up video | `Design` | ✅ **Done** |
| [x] 🐛 **Bug Fix:** Make stepper motor more smooth | `Bug` | ✅ **Done** |
| [x] 🐛 **Bug Fix:** Handle case where shared memory does not start causing errors | `Bug` | ✅ **Done** |
| [x] 🐛 **Bug Fix:** periodic force sensor null value (patched 0.1.2- too fast polling) | `Bug` | ✅ **Done**  |
| [x] 🖥 **Hardware:** Fix wheel attachment | `Hardware` | ✅ **Done**  |

---

## 🌟 **Major Release 0.3.0: Automation and quality of life updates** 

### Release Status: ⏳ Pending 

**Goal:** Make code self starting and self sufficient 

| Task | Category | Status |
|------|----------|--------|
| [x] ✨ **Feature:** Move for duration command | `Feature` |  ✅ **Done**   |
| [x] ✨ **Feature:** Automatic Start Up on boot| `Feature` |  ✅ **Done**  |
| [x] ✨ **Feature:** Make generic input fields on the UI| `Feature` | ✅ **Done**  |
| [x] 🎨 **Design:** Add Protocol Step Tracker | `Design` |  ✅ **Done**  |
| [x] 🎨 **Design:** Boot up splash screen | `Design` |  ✅ **Done**  |
| [x] 🎨 **Design:** Add subject information blanks | `Design` |  ✅ **Done**  |
| [x] 📝 **Documentation:** Add more to release 0.3.0 todo | `Docs` |  ✅ **Done**  |
| [x] 🔧 **Refactor:** Clean up code in `stepper_motor.py` | `Refactor` |  ✅ **Done**   |
| [x] 🔧 **Refactor:** Add project folder to redis | `Refactor` |  ✅ **Done**  |
| [x] 📝 **Documentation:** Create README with setup instructions | `Docs` |  ✅ **Done** |


---

## 🌟 **Major Release 0.4.0: Final Touches

### Release Status: ⏳ Pending 

**Goal:** Prepare and educate for future use
| Task | Category | Status |
|------|----------|--------|
| [ ] ✨ **Feature:** Protocol pause feature | `Feature` | ⏳ Pending  |
| [ ] ✨ **Feature:** Protocol duration estimator | `Feature` | ⏳ Pending  |
| [ ] ✨ **Feature:** PDF export | `Feature` | ⏳ Pending |
| [ ] 🎨 **Design:** Expose limit switches to UI and other connection status | `Design` | ⏳ Pending |
| [ ] 🎨 **Design:** Optional color code graph data to protocol step live| `Design` | ⏳ Pending |
| [ ] 🐛 **Bug Fix:** Check scale on 7inch screen | `Bug` | ⏳ Pending |
| [ ] ✨ **Feature:** Conversion to MATLAB biax code angle vs. force graph | `Feature` | ⏳ Pending |
| [ ] 🎨 **Design:** Add an optional notes section to UI, have save in folder| `Design` | ⏳ Pending |
| [ ] ✨ **Feature:** Save settings.txt and variables to folder name | `Feature` | 🟡 **In Progress** |

---

# 📋 Wiki todo ideas
* faq
* Create a master file of some sorts that contains subject information, protocol to be run, and UI preferences.
* ID tags are 4 digits number
* Date year moth day (all together) _ animal ID _ trial number (1 default)
Ex: 20250105_6419