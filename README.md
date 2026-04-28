# AutoRemediate AI: Project 7 - Vulnerability Assessment and Remediation Plan

## 📌 Project Overview
This project focuses on transitioning from manual vulnerability management to **Autonomous Incident Response**. Instead of just identifying security weaknesses, we have developed a Python-based orchestrator that interacts with the **Nessus API** to automatically remediate critical vulnerabilities on a target system (**Metasploitable 2**) via secure SSH scripts.

**Instructor:** Eng. Ahmed Attia
**Track:** Cyber Security Incident Response Analyst

---

## 🚀 Key Features
* **Automated Scanning:** Triggering and monitoring vulnerability scans via Nessus API.
* **Intelligent Parsing:** Automatically filtering JSON scan results to identify "Critical" severity risks.
* **Autonomous Remediation:** Executing pre-defined Bash scripts via SSH to patch vulnerabilities without human intervention.
* **Real-Time Dashboard:** A professional UI (Command Center) built to visualize threat levels and remediation success rates.

---

## 📅 Project Timeline (4-Week Sprint)
* **Week 1: Vulnerability Assessment Preparation** - Defining scope and configuring Nessus/VirtualBox.
* **Week 2: Conduct Vulnerability Assessment** - Executing active scans and analyzing security posture.
* **Week 3: Develop Remediation Plan** - Prioritizing risks and developing automation logic.
* ]**Week 4: Implement and Verify Fixes** - Executing the Python Orchestrator and performing follow-up verification scans.

---

## 👥 Task Assignment & Roles
1.  **Infrastructure Architect:** Virtual environment setup (VirtualBox) and SSH configuration.
2.  **API Integration Specialist:** Nessus API management and key generation.
3.  **Threat Intelligence Analyst:** Scan execution and JSON data export.
4.  **Logic Developer:** Python script development for vulnerability filtering.
5.  **Automation Engineer:** Development of remediation scripts (Bash) and Paramiko integration.
6.  **DevOps & Quality Lead:** GitHub management, final verification, and UI prototyping.

---

## 💻 Technology Stack
* **Target OS:** Metasploitable 2 (Linux).
* [cite_start]**Security Tools:** Nessus Essentials API.
* **Backend:** Python 3.x (Requests, Paramiko libraries).
* **Frontend:** Lovable.ai (React/Tailwind Dashboard).
* **Environment:** VirtualBox.

---

## 🛠️ Installation & Setup
### System Requirements
* **Hardware:** Minimum 8GB RAM, 50GB Free Disk Space.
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
    * Add your Nessus API Keys and Target IP to the `config.json` file.

---

## 📄 Deliverables & Documentation
The following documents are located in the `/docs` folder:
* `Tool Configuration Documentation`
* `Assessment Scope Document`
* =`Vulnerability Scan Report (JSON/PDF)`
* `Initial Analysis Document`
* `Prioritization Report`
* `Remediation Plan`
* `Verification Report`
* `Final Remediation Report`

---

## 📊 KPIs (Success Metrics)
* **MTTR (Mean Time to Remediate):** Aiming for < 5 minutes for critical patches.
* **Remediation Success Rate:** 100% of "Critical" severity vulnerabilities fixed.
* **System Stability:** 0% unintended downtime during automated patching.
