# 🌌 Ignition Galaxy Link AI
### **Industrial Intelligence & Dependency Visualization for Ignition SCADA**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: Ignition](https://img.shields.io/badge/Platform-Inductive%20Automation-orange)](https://inductiveautomation.com/)
[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Try_It_Now-brightgreen?style=for-the-badge)](https://ignitiongalaxy.onrender.com/nexuslink-galaxy.html)

Ignition Galaxy Link AI is a high-performance, D3-powered visualization tool that maps the "hidden" dependencies in your Ignition projects. Instantly see how Perspective Views, Python Scripts, and Tags interact in a force-directed "Galaxy" graph.

---

## 📺 See It In Action

[![Watch the Demo](https://img.shields.io/badge/▶_Watch_Demo_on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/posts/sundarindustry40_inductiveautomation-ignitionscada-opensource-ugcPost-7433556417627787264-QyNr)

> *In this video: Drag-and-drop exports, navigating the Galaxy, and AI-powered Logic Doctor analysis.*
---

## 🚀 Two Ways to Use

### 1. The Browser Visualizer (Instant)
The `nexuslink-galaxy.html` is a standalone tool.
- **Download:** Grab the HTML file.
- **Run:** Open in Chrome/Edge.
- **Use:** Drag your `.zip` project export onto the canvas. No server required for basic visualization.

### 2. The Logic Doctor (Full AI Analysis)
To unlock AI code reviews and risk assessment:
1. Run the `nexuslink_backend` (requires Python or the compiled .exe).
2. Set your Gemini API Key in the Settings panel.
3. Analyze scripts in real-time for industrial failure modes.

---

## 🛠 Features
- **Force-Directed Dependency Mapping:** Identify "God Scripts" and orphaned tags.
- **AI Logic Doctor:** Specifically trained to find `time.sleep` risks, SQL injection, and infinite loops in Ignition.
- **Blast Radius Analysis:** See exactly what breaks if you change a specific tag or script.
- **Zero-Install UI:** Runs entirely client-side for maximum security.

---

## Licensing
This project operates under a **Dual-License Architecture**:

- **Community Layer:** `nexuslink-galaxy.html` and `client_api.py` are **MIT Licensed**. We encourage community forks and UI improvements!
- **Intelligence Layer:** The backend engines (`fastapi_parser.py` and `gemini_logic_doctor.py`) are **Proprietary**.
  - Redistribution of the source code for these modules is strictly prohibited.
  - For commercial use or white-labeling, contact [sundar.mn@mail.com].

---

## 🤝 Contributing
Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.


*Disclaimer: Ignition Galaxy Link AI is an independent community tool and is not affiliated with Inductive Automation.*




