# Privacy Policy - File Organizer Pro

**Last Updated:** January 30, 2026

**Developer:** AEB DevLabs

---

## Introduction

File Organizer Pro ("we", "our", or "the Software") is developed by AEB DevLabs and is committed to protecting your privacy. This Privacy Policy explains how our desktop application handles your data.

**Summary: File Organizer Pro is a 100% offline application. We do not collect, transmit, or store any of your personal data.**

---

## Data Collection

### What We DO NOT Collect

File Organizer Pro is a **completely offline application** that:

- ❌ **Does NOT collect any personal information**
- ❌ **Does NOT transmit any data over the internet**
- ❌ **Does NOT use analytics or tracking**
- ❌ **Does NOT require user accounts or registration**
- ❌ **Does NOT access cloud services**
- ❌ **Does NOT share any data with third parties**
- ❌ **Does NOT contain advertisements**
- ❌ **Does NOT use cookies or web tracking**

### What the Application Accesses Locally

To perform its file organization functions, the Software accesses the following data **locally on your computer only**:

| Data Type | Purpose | Storage |
|-----------|---------|---------|
| **File metadata** | Names, paths, sizes, dates | Temporary (memory only) |
| **File content hashes** | Duplicate detection (SHA-256) | Temporary (memory only) |
| **Image fingerprints** | Similar image detection (pHash) | Temporary (memory only) |
| **Application settings** | Your preferences | Local config file |
| **Safe Trash metadata** | Track deleted files for recovery | Local metadata file |

**All this data remains entirely on your computer and is never transmitted anywhere.**

---

## Data Storage

### Configuration Files
- Application settings are stored locally in your user profile directory
- **Location:** `%USERPROFILE%\.file_organizer_pro\`
- Contains only your preferences (language, analysis options, etc.)

### Safe Trash
- Deleted files are moved to a local folder for recovery
- **Location:** `%USERPROFILE%\.file_organizer_trash\`
- You have full control to restore or permanently delete these files

### Log Files
- Activity logs are stored only in memory during the session
- Logs are **not** saved to disk unless you explicitly export them
- No persistent logging of your file operations

---

## Data Security

Since File Organizer Pro operates entirely offline:

- **No network transmission** = No risk of data interception
- **No cloud storage** = Your files never leave your device
- **No external servers** = No data breaches possible
- **Local processing only** = Maximum privacy

File hashes computed for duplicate detection are:
- Calculated locally using standard SHA-256 algorithm
- Used only for comparison, not stored permanently
- Discarded when the application closes

---

## Your Rights and Controls

You have **complete control** over all data:

| Action | How to Do It |
|--------|--------------|
| **Delete settings** | Remove the `.file_organizer_pro` folder |
| **Delete trash data** | Empty the Safe Trash or delete `.file_organizer_trash` folder |
| **Remove all data** | Uninstall the Software and delete the folders above |
| **Export data** | Not applicable - no data is stored externally |

---

## Third-Party Services

File Organizer Pro:

- Does **NOT** integrate with any third-party services
- Does **NOT** use any external APIs
- Does **NOT** include any analytics platforms (Google Analytics, etc.)
- Does **NOT** include any advertising networks
- Does **NOT** use any telemetry or crash reporting services

### Third-Party Libraries

The Software uses open-source libraries for functionality:
- These libraries are bundled with the application
- They do not transmit any data externally
- Their licenses are included with the Software

---

## Children's Privacy

File Organizer Pro does not collect any personal information from anyone, including children under 13 years of age (or the applicable age in your jurisdiction).

Since no data is collected, there are no special provisions needed for children's data.

---

## International Users

This Software operates entirely offline and does not transfer any data across borders. Your data stays on your local device regardless of your location.

---

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be reflected in the "Last Updated" date above.

Since the Software is offline, we cannot notify you of policy changes directly. We recommend checking this policy periodically if you have privacy concerns.

---

## Contact and Support

For questions about this Privacy Policy:

- **GitHub Issues:** https://github.com/AEB-DevLabs/FileOrganizerPro/issues
- **Support:** Open an issue on our GitHub repository

---

## Summary

**File Organizer Pro respects your privacy completely:**

| Privacy Aspect | Status |
|----------------|--------|
| Personal data collection | ❌ None |
| Internet connection required | ❌ No |
| Data transmission | ❌ None |
| Third-party data sharing | ❌ None |
| Analytics/Tracking | ❌ None |
| Cloud storage | ❌ None |
| Advertisements | ❌ None |
| User accounts | ❌ Not required |

---

**Your files stay on your computer. Your data stays private. Period.**

---

*© 2026 AEB DevLabs. All rights reserved.*
