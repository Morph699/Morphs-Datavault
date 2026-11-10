<img width="1280" height="720" alt="DataVault" src="https://github.com/user-attachments/assets/57d703ed-3458-495a-907f-6927072fb14b" />

### **Morphs DataVault v2.3**
*Air-Gapped, Zero-Knowledge Personal Cryptographic Safe*

---

#### **Overview**
**Morphs DataVault** is a lightweight, zero-knowledge, 100% offline personal safe designed to securely store, manage, and transfer sensitive digital credentials with zero cloud exposure. Built with cross-platform parity across mobile/Android hybrid web environments and native Windows desktop GUI (PowerShell WinForms / compiled PS2EXE), DataVault operates strictly in local memory and client storage. There are no remote backends, telemetry pipelines, or third-party servers—your encrypted data never leaves your device unless explicitly exported by you.

---

#### **Core Architectural & Security Highlights**

* **Military-Grade Cryptographic Pipeline:**
  * **Key Derivation (KDF):** Authenticated key generation using **PBKDF2-SHA256 with 310,000 rounds** and a cryptographically secure 16-byte random salt.
  * **Web / Android Cipher:** Leverages the native Web Crypto API (`window.crypto.subtle`) utilizing **AES-256-GCM** with a dynamic 12-byte IV and a 128-bit integrity authentication tag.
  * **Windows Desktop Cipher:** Native .NET `Aes` engine operating in **CBC mode with constant-time HMAC-SHA256** integrity verification to prevent padding-oracle and bit-flipping attacks.
  * **Unified `.mvault` Specification:** Standardized, interoperable encrypted JSON envelope schema facilitating cross-platform backups and file parity across web and desktop editions.

* **Dual Auto-Lock Sentry Protocol:**
  * **20-Second Inactivity Purge:** Live background interaction monitors (`mousemove`, `keydown`, `touchstart`, `scroll`) continuously reset an idle clock. After 20 seconds of inactivity, memory is scrubbed and the interface immediately transitions to the locked state.
  * **App-Switch & Minimize Shield:** Immediate session destruction and key erasure triggered on tab switches (`visibilitychange` / `document.hidden`) on mobile/web, or on window minimization (`WindowState -eq Minimized`) on Windows desktop.

* **Categorized Asset Management:**
  * Dedicated metadata structures tailored for **Account Passwords**, **Wi-Fi Network SSIDs & Keys**, **Developer API Tokens**, **Ecosystem Product Keys**, and **Secure Recovery Notes / Seed Phrases**.
  * Real-time search and filter index with instant category counts and one-click clipboard copying.
  * Visual mask toggles (`••••••••••••••••` $\leftrightarrow$ raw payload) with in-memory state isolation.

* **Air-Gapped Morphs Beam & Transfer Engine:**
  * **Procedural Dynamic QR Transfer:** Generates high-density visual payloads on HTML5 `<canvas>` with finder patterns for direct, air-gapped camera sync between offline devices.
  * **Envelope Clipboard Bridge:** Allows instant one-click copying and pasting of encrypted raw `.mvault` envelopes for manual secure channel transmission.
  * **Universal Downloader Integration:** Android WebView/PWA compatible export cascade handling native Share Sheets, Blob creation, and ephemeral storage failovers without native `DownloadManager` URI stalls.

* **Ergonomics & Visual Customization:**
  * **WCAG AAA 10-Theme Palette Matrix:** Features Soft Slate Light, Dark Stealth, Matrix Green, Cyber Yellow, Cyberpunk Pink, Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset Amber.
  * **Dynamic Typography Scaling:** Seamless switching across Small (11px / 8.5pt), Medium (13px / 10pt baseline), Large (15px / 11.5pt), and Extra Large (17px / 13pt) layouts.
  * **Hardware Dead-Zone Safe Buffer:** Toggleable spacer shifting UI elements safely below display cutouts, physical notches, or damaged digitizer rows.
  * **Zero-Reload In-Memory Reset:** Safe factory purging of local storage, IndexedDB, and cache buckets without triggering white-screen web container stalls or breaking local hardware hooks.
