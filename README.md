# 🛡️ Task 3: Basic Vulnerability Scan on My PC

## 🎯 Objective
To identify common vulnerabilities on my personal computer using free vulnerability scanning tools.

---

## 🧰 Tools Used
- **OpenVAS Community Edition** *(Free vulnerability scanner)*  
  *(Alternative: Nessus Essentials)*

---

## ⚙️ Steps Followed

1. **Installed OpenVAS** using the Greenbone Community Edition installer.  
2. **Configured the target** as my local machine IP (127.0.0.1).  
3. **Started a full system vulnerability scan.**  
4. Waited for the scan to complete (took around 45 minutes).  
5. **Reviewed the scan report** to identify vulnerabilities and their severity levels.  
6. **Researched mitigations** for critical vulnerabilities.  
7. **Documented findings** and took screenshots of results.

---

## 📊 Key Findings

| Vulnerability | Severity | Description | Mitigation |
|----------------|-----------|--------------|-------------|
| Outdated OpenSSL version | High | System using older version with known exploits | Updated OpenSSL to latest version |
| SMB Signing Disabled | Medium | Allows potential MITM attacks | Enabled SMB signing in Windows policies |
| Weak Password Policy | Medium | Local accounts allowed simple passwords | Enforced stronger password policy |

---

## 🧩 Concepts Learned

- What vulnerability scanning is and how it differs from penetration testing  
- How tools like OpenVAS detect system and software vulnerabilities  
- Understanding **CVSS (Common Vulnerability Scoring System)**  
- How to prioritize vulnerabilities based on risk levels  
- Basic steps in **risk assessment** and **system hardening**

---

## 🖼️ Screenshots
*(Include screenshots in a folder named `screenshots/`)*  
- Target setup  
- Scan in progress  
- Final scan report summary

---

## 🧠 Interview Questions & Answers

**1. What is vulnerability scanning?**  
It is the process of automatically identifying security weaknesses in systems or software.

**2. Difference between vulnerability scanning and penetration testing?**  
Scanning detects known weaknesses automatically, while penetration testing involves manually exploiting them to assess real impact.

**3. What is CVSS?**  
CVSS (Common Vulnerability Scoring System) provides a numerical score (0–10) that indicates the severity of a vulnerability.

**4. What is a false positive?**  
When a scanner reports a vulnerability that does not actually exist.

---

## 🧾 Outcome
This task provided hands-on experience in identifying and analyzing PC vulnerabilities using OpenVAS, and improved understanding of CVSS scores, risk prioritization, and remediation techniques.

---

