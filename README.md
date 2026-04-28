# AutoRemediate AI: Project 7 - Vulnerability Assessment and Remediation Plan

## 📌 Project Overview
This project focuses on transitioning from manual vulnerability management to **Autonomous Incident Response**. [cite_start]Instead of just identifying security weaknesses, we have developed a Python-based orchestrator that interacts with the **Nessus API** to automatically remediate critical vulnerabilities on a target system (**Metasploitable 2**) via secure SSH scripts[cite: 6, 7].

**Instructor:** Eng. [cite_start]Ahmed Attia [cite: 2]
[cite_start]**Track:** Cyber Security Incident Response Analyst [cite: 37]

---

## 🚀 Key Features
* **Automated Scanning:** Triggering and monitoring vulnerability scans via Nessus API.
* **Intelligent Parsing:** Automatically filtering JSON scan results to identify "Critical" severity risks.
* **Autonomous Remediation:** Executing pre-defined Bash scripts via SSH to patch vulnerabilities without human intervention.
* **Real-Time Dashboard:** A professional UI (Command Center) built to visualize threat levels and remediation success rates.

---

## 📅 Project Timeline (4-Week Sprint)
* [cite_start]**Week 1: Vulnerability Assessment Preparation** - Defining scope and configuring Nessus/VirtualBox[cite: 9, 10].
* [cite_start]**Week 2: Conduct Vulnerability Assessment** - Executing active scans and analyzing security posture[cite: 15, 16].
* [cite_start]**Week 3: Develop Remediation Plan** - Prioritizing risks and developing automation logic[cite: 21, 22].
* [cite_start]**Week 4: Implement and Verify Fixes** - Executing the Python Orchestrator and performing follow-up verification scans[cite: 27, 28].

---

## 👥 Task Assignment & Roles
1.  [cite_start]**Infrastructure Architect:** Virtual environment setup (VirtualBox) and SSH configuration[cite: 45].
2.  **API Integration Specialist:** Nessus API management and key generation.
3.  **Threat Intelligence Analyst:** Scan execution and JSON data export.
4.  **Logic Developer:** Python script development for vulnerability filtering.
5.  **Automation Engineer:** Development of remediation scripts (Bash) and Paramiko integration.
6.  **DevOps & Quality Lead:** GitHub management, final verification, and UI prototyping.

---

## 💻 Technology Stack
* [cite_start]**Target OS:** Metasploitable 2 (Linux)[cite: 12].
* [cite_start]**Security Tools:** Nessus Essentials API[cite: 12].
* **Backend:** Python 3.x (Requests, Paramiko libraries).
* **Frontend:** Lovable.ai (React/Tailwind Dashboard).
* **Environment:** VirtualBox.

---

## 🛠️ Installation & Setup
### System Requirements
* [cite_start]**Hardware:** Minimum 8GB RAM, 50GB Free Disk Space[cite: 107].
* **Software:** VirtualBox, Python 3.10+, Nessus Essentials.

### Installation Steps
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/project-7-remediation.git](https://github.com/your-username/project-7-remediation.git)
    ```
2.  **Setup Virtual Environment:**
    * Import `Metasploitable 2` into VirtualBox.
    * Configure Network as "Host-Only Adapter".
3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Configuration:**
    * [cite_start]Add your Nessus API Keys and Target IP to the `config.json` file[cite: 108].

---

## 📄 Deliverables & Documentation
[cite_start]The following documents are located in the `/docs` folder[cite: 41]:
* [cite_start]`Tool Configuration Documentation` [cite: 13]
* [cite_start]`Assessment Scope Document` [cite: 14]
* [cite_start]`Vulnerability Scan Report (JSON/PDF)` [cite: 19]
* [cite_start]`Initial Analysis Document` [cite: 20]
* [cite_start]`Prioritization Report` [cite: 25]
* [cite_start]`Remediation Plan` [cite: 26]
* [cite_start]`Verification Report` [cite: 31]
* [cite_start]`Final Remediation Report` [cite: 32]

---

## 📊 KPIs (Success Metrics)
* [cite_start]**MTTR (Mean Time to Remediate):** Aiming for < 5 minutes for critical patches[cite: 47].
* **Remediation Success Rate:** 100% of "Critical" severity vulnerabilities fixed.
* **System Stability:** 0% unintended downtime during automated patching.
