# mobile-app-security-checklist

This repository documents a practical, real-world approach to **mobile application security** for modern platforms:

**Flutter · React Native · Android · iOS**  
Focus areas: **Fintech and Health applications**

The checklist is built on a simple but important assumption:

> **Mobile apps run in a hostile environment.**  
> Devices can be rooted or jailbroken, networks can be monitored, and client-side code must never be fully trusted.

Instead of aiming for impossible guarantees, this guide focuses on:
- Reducing trust in the client
- Limiting the impact of compromise
- Increasing the cost of abuse
- Detecting risk early through runtime signals

The content reflects how security decisions are actually made in senior engineering teams, balancing usability, platform limitations, regulatory expectations, and real attack models.

This is **not** a beginner guide and **not** a copy of OWASP lists.  
It is a curated checklist based on practical experience with:
- Secure local storage and screen privacy
- Network hardening and API tamper detection
- Zero-Trust identity and session handling
- RASP-style runtime defenses
- Supply-chain and third-party SDK risk

The goal is to provide a clear reference that mobile engineers can:
- Use as a personal security baseline
- Link from production app repositories
- Reference during architecture discussions or interviews

Security evolves, platforms change, and trade-offs are unavoidable, this checklist aims to capture what *holds up in practice* in 2025–2026.

# 🛡️ The Senior Mobile App Security Checklist (2025–2026)

**Target:** Flutter, React Native, Android, iOS (Fintech & Health)

### 1. Data Storage: The "Hostile Environment" Mindset
**The Reality:** The device is untrusted. If you store secrets, assume they can be read by a rooted OS.

* **Secrets Management:**
    * **Flutter:** Use `flutter_secure_storage` (ensure `encryptedSharedPreferences: true` on Android).
    * **React Native:** Use `react-native-keychain` (preferable over `react-native-encrypted-storage` for better biometric integration).
    * **iOS Native:** Use `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`.
* **Database Encryption (AES-GCM Nuance):**
    * Encrypt sensitive fields using **AES-GCM (256-bit)** when storing data in local DBs (Hive, SQLite).
    * ⚠️ **Critical Detail:** Ensure a **unique IV (Initialization Vector)** is used for every encryption operation. Never reuse IVs with the same key.
    * **Key Storage:** The encryption key itself must live in the Keystore/Keychain, never in the code.
* **Screen Privacy (Fintech/Health):**
    * Prevent sensitive data from appearing in the App Switcher or screenshots.
    * **Android:** `window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)`
    * **iOS:** Blur the view when the app resigns active (SceneDelegate / AppDelegate).
    * **Libraries:** `secure_application` (Flutter) or `react-native-privacy-snapshot`.

### 2. Network Security: Resilience & Monitoring
**The Reality:** Man-in-the-Middle (MitM) is easy. TLS alone is not enough for high-value targets.

* **Certificate Pinning (Modernized):**
    * Do not pin leaf certificates. Pin the **Subject Public Key Info (SPKI)** of the intermediate CA.
    * **Flutter:** `http_certificate_pinning` or native configuration via Dio.
    * **React Native:** `react-native-ssl-pinning`.
* **Certificate Transparency (CT):**
    * **Nuance:** CT cannot reliably be enforced client-side on mobile due to OS fragmentation.
    * **Action:** Treat CT as **backend monitoring**, not app enforcement. Rely on server logs to detect misissued certs.
* **API Request Signing:**
    * Implement HMAC or RSA signing of the request body.
    * ⚠️ **Senior Nuance:** Request signing **does not establish trust** (the client key can be stolen); it only **increases the cost of tampering** and stops basic automated tampering.

### 3. Authentication & Identity: Zero-Trust
**The Reality:** "Logged in" != "Secure".

* **Biometric Authenticity:**
    * Don't just check `localAuth.authenticate() == true`.
    * **Action:** Use crypto-backed biometrics where the private key is only unlocked by a successful biometric scan (e.g., via `react-native-keychain` with access control flags).
* **Device Attestation:**
    * **Tools:** Play Integrity API (Android) and App Attest (iOS).
    * **Libraries:** `safe_device` (Flutter) or `react-native-device-info` / native bridges.
    * ⚠️ **Senior Nuance:** Attestation does not strictly stop emulators. It **reduces abuse** and stops casual automation/replay attacks. It must be combined with backend rate limiting.
* **Session Management:**
    * Short-lived Access Tokens (15-30 min).
    * **Inactivity Timeout:** Clear sensitive in-memory variables (not just UI state) after X minutes of inactivity or background time.

### 4. RASP & Code Resilience
**The Reality:** You cannot prevent reverse engineering, only delay it.

* **RASP (Runtime Application Self-Protection):**
    * **Definition:** "RASP-style defenses" are **best-effort signals**, not guaranteed prevention.
    * **Libraries:**
        * **Flutter:** `free_rasp`
        * **React Native:** `react-native-jailbreak-term` or `react-native-jail-monkey`.
* **Root/Jailbreak Detection:**
    * **Nuance:** Detection is **probabilistic and signal-based** (Magisk Hide is very good).
    * **Action:** If positive, do not just crash. Fail silently or disable specific high-risk features (e.g., "Transaction disabled due to insecure environment").
* **Debuggers & Emulators:**
    * Detect if a debugger is attached (e.g., `ptrace` checks on iOS).
    * Detect common emulator artifacts (generic builds, missing sensors), treated as risk signals rather than absolute blockers.

### 5. Supply Chain & Build Hygiene
**The Reality:** Your code may be safe, but a third-party dependency can still compromise user data.

* **SBOM (Software Bill of Materials):**
    * Generate an SBOM for every release to track transitive dependencies. (Required for many 2026 Fintech audits).
* **Symbol Management:**
    * **Action:** Strip symbols from release binaries (`--release` / `minifyEnabled true`).
    * **Nuance:** Upload `.map` or `dSYM` files **only** to trusted private crash reporters (Sentry, Firebase). Never include them in the `.ipa` or `.apk`.
* **Privacy Manifests (iOS):**
    * Strictly define `PrivacyInfo.xcprivacy`. If you access APIs that require a declared reason (per Apple’s privacy manifest rules), you must explicitly justify their usage.

**Author**: Monir Ebrahimi Aghdam [[GitHub](https://github.com/Monirebrahimi)/[LinkedIn](https://www.linkedin.com/in/monir-ebrahimiaghdam/)]
