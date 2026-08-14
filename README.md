# 📷 CamPhish — Security Awareness & Research

<p align="center">
  <img src="https://img.shields.io/badge/Security-Research-critical?style=for-the-badge" alt="Security Research">
  <img src="https://img.shields.io/badge/Privacy-Awareness-blue?style=for-the-badge" alt="Privacy Awareness">
  <img src="https://img.shields.io/badge/Educational-Use-green?style=for-the-badge" alt="Educational Use">
</p>

<p align="center">
  <strong>A security-awareness project demonstrating the privacy risks associated with browser camera and geolocation permissions.</strong>
</p>

---

## ⚠️ Disclaimer

> **This project is intended strictly for authorized security research, education, and controlled laboratory environments.**

The project demonstrates how malicious-looking web pages can abuse **browser camera and geolocation permissions** when a user grants access.

Do **not** use this project to:

* Capture another person's camera without informed consent
* Collect someone's location without authorization
* Deploy deceptive pages against real users
* Harvest or retain personal information
* Conduct phishing, surveillance, or unauthorized security testing

Use only against systems, devices, accounts, and users for which you have explicit permission.

The author and contributors are not responsible for misuse of this software.

---

## 🎯 Project Overview

CamPhish is a security-awareness demonstration project designed to help researchers and students understand the privacy implications of browser permission APIs.

The repository contains examples involving:

* 📷 Browser camera permissions
* 📍 Browser geolocation permissions
* 🌐 Client/server communication
* 🐘 PHP-based server-side processing
* 🖥️ HTML/JavaScript browser interfaces
* 🐚 Shell automation
* 📝 Server-side logging

The primary educational goal is to demonstrate **why browser permission prompts should be treated as security-sensitive events**.

---

## 🧰 Technologies

<p>
  <a href="https://www.php.net/">
    <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML">
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  </a>
  <a href="https://www.gnu.org/software/bash/">
    <img src="https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">
  </a>
</p>

### Language Breakdown

| Language      | Purpose                                              |
| ------------- | ---------------------------------------------------- |
| 🐘 PHP        | Server-side request handling and demonstration logic |
| 🟨 JavaScript | Browser APIs and client-side interaction             |
| 🌐 HTML       | Demonstration pages and user interface               |
| 🐚 Shell      | Project automation and helper scripts                |

---

## 📁 Project Structure

```text
CamPhish/
│
├── camphish.sh
├── cleanup.sh
│
├── *.html
│   └── Browser demonstration interfaces
│
├── *.php
│   └── Server-side demonstration components
│
├── LICENSE
└── README.md
```

---

## 🔬 Security Concepts Demonstrated

### Camera Permissions

Modern browsers provide APIs that allow websites to request access to cameras.

This project can be used in a controlled environment to demonstrate why users should carefully review camera permission requests.

### Geolocation Permissions

Browsers can expose location information after the user grants permission.

Security-awareness exercises can use this concept to demonstrate the potential privacy impact of unnecessarily granting location access.

### Social Engineering Awareness

The project also illustrates an important security principle:

> **A technically legitimate browser permission can still be abused through social engineering.**

Users should therefore verify:

1. Which website is requesting access.
2. Why the website needs the permission.
3. Whether the request is expected.
4. Whether the website is trustworthy.
5. Whether the permission can safely be denied.

---

## 🛡️ Defensive Recommendations

Organizations can reduce the risk associated with browser permission abuse by:

* Educating users about permission prompts.
* Limiting browser permissions for untrusted websites.
* Using managed browser policies where appropriate.
* Monitoring suspicious websites and domains.
* Training employees against social-engineering techniques.
* Reviewing camera and location permissions regularly.
* Using isolated environments for security demonstrations.

---

## 🧪 Recommended Lab Environment

For educational testing, use an isolated environment such as:

```text
┌─────────────────────────────┐
│        Test Machine         │
│                             │
│  ┌───────────────────────┐  │
│  │ Isolated Browser      │  │
│  │                       │  │
│  │ Test Account          │  │
│  │ Test Camera           │  │
│  │ Test Network          │  │
│  └───────────────────────┘  │
│                             │
└─────────────────────────────┘
```

Never test against people or devices without explicit authorization.

---

## 🔐 Privacy & Data Handling

Any security demonstration involving camera or location APIs should follow these principles:

* Obtain explicit informed consent.
* Use test data whenever possible.
* Avoid collecting unnecessary information.
* Store test data only temporarily.
* Delete collected demonstration data after testing.
* Never publish captured personal information.
* Do not expose sensitive logs in a public repository.

**Do not commit captured images, location records, logs, credentials, or other personal information to GitHub.**

---

## 🚀 Research Objectives

This repository can support research and coursework covering:

* Browser security
* Web privacy
* Social engineering
* Permission abuse
* Security awareness
* Client-side APIs
* Privacy-preserving web design
* Ethical penetration testing

---

## 📊 Security Awareness Checklist

* [ ] Verify the website before granting permissions.
* [ ] Check whether camera access is actually necessary.
* [ ] Check whether location access is actually necessary.
* [ ] Deny unexpected permission requests.
* [ ] Review browser permissions regularly.
* [ ] Use isolated environments for security experiments.
* [ ] Obtain authorization before conducting security testing.
* [ ] Remove test data after completing an experiment.

---

## 🤝 Contributing

Contributions focused on **defensive security, privacy awareness, documentation, detection, and safe laboratory research** are welcome.

Please avoid contributions that facilitate:

* Unauthorized surveillance
* Credential theft
* Covert data collection
* Privacy invasion
* Real-world phishing campaigns

---

## 📜 License

This project is distributed under the terms of the **GNU General Public License v3.0**.

See [`LICENSE`](LICENSE) for the complete license text.

---

## ⭐ Educational Purpose

If you are using this repository for cybersecurity learning, focus on understanding the defensive lesson:

**Never grant sensitive browser permissions simply because a webpage asks for them.**

Security testing should always be performed with **authorization, informed consent, and appropriate isolation**.

---

<p align="center">
  <strong>🔐 Learn security. Test responsibly. Respect privacy.</strong>
</p>
