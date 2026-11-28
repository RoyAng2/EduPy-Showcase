# Security Policy

## Overview & Repository Role

**ΛRCHIXROBOTICS** takes the security of **EduPy** and its users seriously.

- **Public Coordination Hub (`RoyAng2/EduPy-Showcase`):** Because EduPy is a proprietary platform, its production source repository is private. This public showcase repository contains **no production application code or credentials** and serves as the **official public security policy and vulnerability disclosure hub** for EduPy.
- **Live Production Application:** **[https://edupy.archixrobotics.com](https://edupy.archixrobotics.com)** (also advertises machine-readable contact metadata at [`/.well-known/security.txt`](https://edupy.archixrobotics.com/.well-known/security.txt)).

---

## Supported Versions

**EduPy** is delivered continuously as a cloud web application and installable Progressive Web App (PWA). Security fixes are deployed directly to the active production environment.

| Version | Environment | Supported |
| :--- | :--- | :---: |
| `1.0.x` (Current) | Live Web & PWA (`edupy.archixrobotics.com`) | ✅ |
| `< 1.0.0` | Pre-release / Legacy builds | ❌ |

---

## Platform Security Architecture

To help researchers evaluate scope accurately, EduPy operates with the following architecture:

1. **Client-Side Python Execution:** User Python scripts execute locally inside the user's browser sandbox (via Skulpt) rather than on remote ΛRCHIXROBOTICS servers.
2. **Per-Account Local Script Isolation:** Saved `.py` scripts are stored locally in the user's browser `localStorage` scoped per authenticated account, and cleared from the active workspace upon sign-out or account deletion.
3. **Authentication & Identity:** Account sign-in is handled via **Google Identity Services (OAuth 2.0)** and **Firebase Authentication** (proxied over HTTPS via `/__/auth/*` on `edupy.archixrobotics.com`), with passwords hashed by Firebase Auth and never stored in plain text.
4. **Transport & Supply-Chain Hardening:** Production traffic enforces HTTPS (`Strict-Transport-Security`), clickjacking protection (`CSP frame-ancestors 'self'`, `X-Frame-Options: SAMEORIGIN`), `Cross-Origin-Opener-Policy`, and Subresource Integrity (`SHA-384` SRI) on pinned third-party libraries.

---

## Scope

### In Scope

We welcome responsible vulnerability reports affecting:

- **Production Web & PWA Application:** `https://edupy.archixrobotics.com` (XSS, CSRF, open redirects, origin/proxy misconfigurations, or Service Worker cache poisoning)
- **Authentication & Account Isolation:** OAuth / Firebase Authentication bypass, cross-account data exposure, or Firebase/Firestore security rule misconfigurations affecting `edupy-7c86d`
- **Public Showcase Repository:** Supply-chain or configuration issues within `RoyAng2/EduPy-Showcase`

### Out of Scope / Non-Qualifying Reports

The following items are known architectural behaviors or prohibited testing methods and **do not qualify** as security vulnerabilities:

- **Public Web SDK Identifiers:** Exposure of the Firebase Web `apiKey`, `projectId`, or Google OAuth Web `client_id` in client network requests. By Google/Firebase design, web app identifiers are public and governed by Authorized Domains and backend Security Rules rather than secret server credentials.
- **Client-Side IP Deterrence Bypass:** Circumventing front-end intellectual property deterrents (such as `F12` / Developer Tools lockout overlays, right-click restrictions, or client bundle obfuscation). These are copyright/UI deterrents, not server security boundaries.
- **Self-XSS or Self-Inflicted Browser Hang:** Pasting payloads into your own browser console/`localStorage`, or writing infinite loops (`while True:`) / memory-heavy scripts in the Python editor that only freeze your own browser tab.
- **Unlocked Shared Devices:** Accessing local browser storage on a physical device left unlocked without signing out.
- **Disruptive Testing (Strictly Prohibited):** Denial-of-Service (DoS/DDoS), automated rate-limit flooding, brute-force attacks, spam, phishing, social engineering, or accessing/modifying another user's account or data.

---

## Reporting a Vulnerability

> [!IMPORTANT]
> **Please do not disclose security vulnerabilities in public GitHub Issues, Discussions, or Pull Requests.**

### 1. GitHub Private Vulnerability Reporting (Recommended)

Submit a confidential security advisory directly through GitHub so our team can investigate and coordinate a fix privately:

- **[Submit a Private Vulnerability Report on GitHub](https://github.com/RoyAng2/EduPy-Showcase/security/advisories/new)**

### 2. Official ΛRCHIXROBOTICS Security Contact

If you cannot use GitHub Private Vulnerability Reporting, contact us directly with the subject **`[EduPy Security Report]`**:

- **Contact Portal:** **[https://www.archixrobotics.com/#contact](https://www.archixrobotics.com/#contact)**
- **Direct Email:** **[royang3828@gmail.com](mailto:royang3828@gmail.com)**

### What to Include

To help us reproduce and remediate your finding quickly, please provide:

1. **Affected URL or Component** (e.g., `edupy.archixrobotics.com`, OAuth proxy `/__/auth/*`, PWA Service Worker)
2. **Vulnerability Category & Potential Impact**
3. **Clear Step-by-Step Reproduction Instructions** or a minimal, non-destructive Proof of Concept (PoC)
4. **Browser / OS / Device Environment**

---

## Response & Coordinated Disclosure

Because **EduPy** is an independent, student-led initiative maintained alongside academic and robotics competition schedules, please allow the following response and remediation windows:

- **Initial Acknowledgment:** Valid reports are reviewed and acknowledged within **7–14 business days** (up to 2 weeks during exam or competition periods).
- **Triage & Assessment:** Confirmed findings are evaluated and prioritized within **14–30 days** of acknowledgment.
- **Remediation & Coordinated Disclosure Window:** Please allow up to **90 days** from report submission (with an optional extension up to **120 days** for complex issues or peak academic periods) for a fix to be verified and deployed before any public disclosure.
- **Good-Faith Safe Harbor:** Researchers who follow the scope and coordinated disclosure timeline in this policy will not face legal action for authorized, non-destructive verification testing.

---

**Copyright © 2026 RoyAng (ΛRCHIXROBOTICS). All Rights Reserved.**
