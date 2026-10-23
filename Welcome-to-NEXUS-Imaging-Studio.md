# Nexus Imaging Studio

Windows disk-imaging and removable-media tools for the Nexus OS development workflow. Version **3.2.13** combines image writing, backup, partition management and verification in a Python/Tk desktop application.

**[Download the desktop components](https://github.com/RDunbar01/Nexus-Imaging-Studio/tree/main/releases/3.2.13)** · [README](https://github.com/RDunbar01/Nexus-Imaging-Studio/blob/main/README.md)

**Flashing, formatting, repartitioning and logical erase can permanently destroy data. Back up the whole disk to another physical device, verify the target identity and use disposable media for evaluation.**

## What it does

- Write supported disk images to selected removable media and report readback verification coverage.
- Back up removable disks to raw images with SHA-256 and acquisition records.
- Inspect and manage partitions, format supported volumes and assign drive letters when the layout and available space permit.
- Scan supported read-only disk images for deleted-file candidates and extract selected results to a separate destination.
- Perform verified logical overwrites and record operation status, errors and bounded recovery responses through AEGIS.

## Engineering contribution

The desktop workflow and AEGIS safety layer bring target-identity checks, protected-disk guards, bounds checks, operation logs and explicit partial-verification reporting to raw disk I/O and Windows storage facilities. AEGIS uses deterministic responses to recognized errors. Its safeguards do not replace checking the selected disk.

## Installation, safety and limits

For a non-destructive local interface preview, install with `python installer.py --no-launch`, then run `python Nexus_Imaging_Studio_v3_2_13_Experimental_exFAT.pyw --preview` from the extracted directory. Preview mode does not enumerate physical disks or enable hardware operations. A successful image write does not make every ISO USB-bootable; logical overwrite does not guarantee firmware-level sanitization or deleted-file recovery.

- **Runtime:** use Windows and standard **64-bit CPython 3.12 with Tkinter/Tcl-Tk**. Python must already be installed. **PyTorch is not required.** Python 3.12 is the recommended interpreter, not certification of a broader Python-version range.
- **Download and installation:** download the entire [3.2.13 package directory](https://github.com/RDunbar01/Nexus-Imaging-Studio/tree/main/releases/3.2.13), not just the installer. Keep installer.py, package_manifest.json and all .nxd files together; follow the [installation instructions](https://github.com/RDunbar01/Nexus-Imaging-Studio/blob/main/releases/3.2.13/INSTALL.txt). There is **no approved standalone hosted browser trial**. An HTML preview cannot perform physical-disk operations.
- **Safety and validation:** back up data and verify the **exact target device** before any authorized write. The audited code fails closed when boot/system/partition safety flags are uncertain, checks bounds and distinguishes partial verification. Tests used safe files and mocks; they do **not** qualify Windows/Tk launch, administrator prompts, real-device writes or native exFAT operations. Existing optional native backends still require their documented consent. See the [validation record](https://github.com/RDunbar01/Nexus-Imaging-Studio/blob/main/releases/3.2.13/RELEASE_VALIDATION.json).
- **Package limits:** each .nxd data component is at most **10,000,000 bytes**; each individual distributed file, before installation, is **below 20,000,000 bytes**. Reconstructed files, installed files and the total download can be larger; these limits do not apply to them.

## Use and attribution

Rich Dunbar / Nexus Emerging Technology. Personal use and internal commercial testing and evaluation are permitted for Nexus-owned material. Distribution, modification, production deployment and other commercial use require express written consent. Third-party licenses and previously granted rights remain unchanged. [license](https://github.com/RDunbar01/Nexus-Imaging-Studio/blob/main/LICENSE) · [evaluation permission (English)](https://github.com/RDunbar01/Nexus-Imaging-Studio/blob/main/COMMERCIAL_EVALUATION_PERMISSION.md).

---

## Historical documentation below: not current release guidance

**The original text below is retained as historical documentation based on the inspected v3.2.4 release. Its version, installation, runtime, license and performance claims are not statements about 3.2.13. Previously granted license rights and upstream licenses, credits and notices remain preserved.**


# Welcome to NEXUS Imaging Studio
### Prepare your boot drive. Verify the result. Use the remaining space.

**Created by Rich Dunbar using AI-assisted coding and an iterative build–measure–learn process.**

NEXUS Imaging Studio is a Windows desktop utility for preparing and managing removable media. I developed it to support Nexus OS testing: flash a supported image, verify the written data and optionally turn the remaining USB capacity into a mounted data partition.

## 🌐 Available languages

The project documentation is available in:

- **English**
- **日本語 — Japanese**
- **한국어 — Korean**

Select your preferred language from the wiki’s page list. Each version covers the development story, features, safeguards, operating limitations and academic references.

日本語版では、開発の背景、機能、安全対策、利用上の制約、参考文献をご覧いただけます。

한국어 페이지에서는 개발 배경, 기능, 안전장치, 사용상의 제한 사항과 참고 문헌을 확인할 수 있습니다.

## 💡 Why I built it

I could not find a free, open-source tool that matched the particular workflow I wanted, so I built my own.

Developing Nexus OS involves repeatedly preparing boot media, testing a build, collecting results and preparing the next revision. I wanted a straightforward interface that brought imaging, verification, storage management and diagnostics together.

## 🧰 Core capabilities

| Tool | Purpose |
|---|---|
| Image flashing | Write a supported image to removable media |
| Readback verification | Compare written data against the source image |
| Remaining-space partition | Create, format and mount an additional data volume |
| Drive management | Reclaim, format and manage partitions |
| Raw-image backup | Save an image with a SHA-256 digest and acquisition manifest |
| Undelete Lab | Attempt bounded recovery from read-only image files |
| Diagnostics | Capture information for troubleshooting and improvement |

The reviewed v3.2.4 application is built with **Python and Tkinter for Windows**. It combines a custom interface with Python standard-library modules and Windows storage facilities.

## 🔁 Built through iteration

```mermaid
flowchart LR
    A["Build"] --> B["Test and measure"]
    B --> C["Learn from evidence"]
    C --> D["Refine"]
    D --> A
    E["Screenshots and diagnostics"] --> C
    F["User feedback"] --> C

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
```

AI-assisted coding supports implementation and revision. Real tests, screenshots, diagnostic logs and user feedback guide the next change.

A working minimum viable product provides something concrete to test. Continued build–measure–learn cycles improve its reliability, clarity and usefulness.

## ✅ My testing experience

**In my own use, NEXUS Imaging Studio has completed hundreds of USB flashes without error.**

This is my reported experience with my test bed, images and media. It is not an independently audited reliability study or a guarantee for every device and configuration.

## ⚠️ Before you use it

**Flashing, formatting, partition deletion and overwrite operations can erase data. Back up important files and verify the selected physical drive before proceeding.**

- Boot compatibility depends on the image, firmware and target hardware.
- An arbitrary ISO is not automatically USB bootable.
- The strict validated boot workflow requires 512-byte logical sectors.
- Recovery cannot guarantee restoration of every deleted file.
- Logical overwrite does not certify controller-level sanitization of flash storage.

See the detailed documentation for supported workflows and limitations.

## 📚 What the wiki covers

- Why I created NEXUS Imaging Studio
- AI-assisted development and build–measure–learn iteration
- The importance of an MVP and continued user feedback
- Flashing, verification and additional data partitions
- Backup, recovery and storage management
- Safeguards, diagnostics and technical boundaries
- Academic references, dependencies and attribution

## 💬 Help improve the next version

When reporting an issue, include:

1. Application and Windows versions.
2. Device model, capacity and logical-sector size.
3. Image identity and hash, where available.
4. Steps to reproduce the issue.
5. Expected and observed behavior.
6. Relevant screenshots and diagnostic output.

Remove private information before sharing logs or screenshots.

---

**Build. Measure. Learn. Verify. Refine.**

*Rich Dunbar · NEXUS Emerging Technology*