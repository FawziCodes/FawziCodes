<div align="center">

# Hey, I'm Fawzi 👋

### Computer Engineering Student · Former AI & Cryptography Engineering Intern · Aspiring Cloud & AI Security Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fawzi-rabah)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fawzirabah6@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/HackedByFawzi)

</div>

---

## 🧠 About Me

- 🎓 Computer Engineering student at **Beirut Arab University** — **4.0 GPA, ranked #1** in the Engineering Department
- 🔐 Former **AI & Cryptography Engineering Intern** at **EFREI – Paris Panthéon-Assas Université** (May – Sep 2026), where I built a privacy-preserving federated learning system for clinical pain detection
- 🚩 Completed TryHackMe's **SOC Level 1** (December 2026) and **AI Security** (January 2027) paths. Ranked **Top 2% worldwide** there, **Top 3 in Lebanon** on the monthly leaderboard
- ☁️ **AWS Certified Cloud Practitioner (CLF-C02)**
- 🌐 IEEE International Member · BAU Undergraduate Student Representative
- 🗣️ Trilingual: Arabic (native), English, Portuguese
- 🎯 Building toward: **SOC → Cloud Security → AI Security Engineering**

---

## 🔬 Research Internship at EFREI Paris (May – Sep 2026)

During my internship I engineered a **privacy-preserving federated learning system** — training a pain-detection model across simulated hospital nodes without any raw patient data ever leaving its source. The stack: differential privacy, AES-256-GCM/RSA-4096 encryption, and **3-of-5 threshold CKKS homomorphic aggregation** so the server never sees an individual hospital's update. I validated the privacy guarantees by attacking my own system with membership inference and gradient inversion attacks — testing privacy empirically, not just assuming it.

I then extended it to **multimodal pain detection**, fusing facial expression, voice, and head pose signals.

> 🔒 *Note: the code for this project is private (EFREI internship deliverable) and can't be shared publicly — happy to walk through the architecture in conversation.*

---

## 🛠️ Tech I Work With

**Security & SOC**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-informational?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-informational?style=flat-square)

**Cloud & DevSecOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![gitleaks](https://img.shields.io/badge/gitleaks-informational?style=flat-square)

**AI & Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Cryptography & Networking**

![TLS](https://img.shields.io/badge/TLS%2FSSL-informational?style=flat-square)
![X.509](https://img.shields.io/badge/X.509-informational?style=flat-square)
![AES](https://img.shields.io/badge/AES--256--GCM-informational?style=flat-square)
![RSA](https://img.shields.io/badge/RSA--4096-informational?style=flat-square)

**Systems & Tools**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## 📌 Featured Projects

| Project | Description |
|---|---|
| 🛡️ **[Detection Engineering Lab](https://github.com/FawziCodes/detection-engineering-lab)** | Detection-as-code pipeline: 21 Sigma rules with KQL and SPL versions, covering 21 MITRE ATT&CK techniques on Windows, Entra ID, Microsoft 365 and AWS. Tested in GitHub Actions on 96 cases (66 from real events). [Coverage site](https://fawzicodes.github.io/detection-engineering-lab/) |
| ☁️ **[AWS Attack → Detect → Auto-Remediate](https://github.com/FawziCodes/aws-adr-lab)** | 3 Stratus Red Team attack scenarios in a sandbox AWS account, fixed automatically with EventBridge and Lambda in **5.1–11.5 s** (median per scenario). Caught a stopped CloudTrail in **4.4 s** vs. **~15 min** for GuardDuty. Built with Terraform/OpenTofu. |
| 🔐 **Federated Learning Privacy System** 🔒 | Privacy-preserving multimodal FL for clinical pain recognition — local DP, AES-256-GCM/RSA-4096, 3-of-5 threshold CKKS aggregation, post-quantum hardened. Evaluated on held-out subjects and audited with membership-inference attacks. *(code private — EFREI deliverable)* |
| 🎣 **[PhishGuard AI](https://github.com/FawziCodes/phishguard-ai)** | Phishing URL detector, 235K+ URLs, 97% accuracy, deployed on Flask/Render.com |
| 📡 **[SFTP-Lite](https://github.com/FawziCodes/sftp-lite)** | Custom encrypted file transfer built from raw TCP sockets — TLS 1.2+, X.509 mutual auth |
| 👓 **[Smart Glass for the Visually Impaired](https://github.com/Cynthiaiissa/smart-glasses-assistive-system)** | Real-time YOLOv8 object detection on Raspberry Pi 4 for assistive tech |
| 🎫 **[IT Helpdesk & Ticketing System](https://github.com/FawziCodes/it-helpdesk-system)** | Full-stack support platform — React/Node/MySQL, RBAC, SLA enforcement, 15-table 3NF schema |

---

## 📜 Certifications

- **AWS Certified Cloud Practitioner (CLF-C02)** — Amazon Web Services (2026)
- **AI Security Learning Path** — TryHackMe, course completion (Jan 2027)
- **SOC Level 1 Learning Path** — TryHackMe, course completion (Dec 2026)
- **Securing AI and Advanced Topics** — Johns Hopkins University (Aug 2025)
- **Introduction to AI for Cybersecurity** — Johns Hopkins University (Jul 2025)
- **Advanced Threat Hunting and Incident Response** — LearnQuest (Aug 2025)
- **Cybersecurity Compliance Framework, Standards & Regulations** — IBM (Aug 2025)
- **Generative AI Cybersecurity & Privacy for Leaders: A Primer** — Vanderbilt University (Jun 2025)
- **Google IT Support** — Google (Mar 2025)

---

<div align="center">

*Open to security research collaborations and internship opportunities in Cloud Security & AI Security.*

</div>
