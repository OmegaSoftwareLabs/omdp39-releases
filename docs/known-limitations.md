# Known Limitations & Security Considerations

While the OMDP39 protocol is mathematically secure and boasts zero-knowledge leakage when splits are executed correctly, users must adhere to strict operational security rules to protect the integrity of their secrets.

---

## 1. Operating Environment
* **Web Browser Environment**: Running the HTML tool inside a browser connected to the Internet poses risks of malware, malicious browser extensions, or swap memory logging.
* **Mitigation**: Always download the standalone `omdp39-tool-vX.Y.Z-offline.html` file, copy it to an **air-gapped, offline system** (e.g., via a clean USB drive), and run it locally in an isolated environment.

---

## 2. Threshold Considerations
* **Math Bound**: The scheme limits threshold configurations to $2 \le t \le n \le 63$.
* **Loss Risk**: If fewer than $t$ shares are available, mathematically zero information about the secret can be recovered. Ensure shares are securely stored in distinct physical geographic locations.

---

## 3. Physical Security
* Never print or store shares on network-connected printers or cloud services.
* Write down or store shares on offline media (e.g., metal backup plates or specialized paper logs).
