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


# NEXUS Imaging Studio
### Build the boot drive. Verify the write. Use the remaining space.

> **Created by Rich Dunbar through AI-assisted coding and repeated build–measure–learn development.**  
> I built NEXUS Imaging Studio to support my Nexus OS workflow: write a bootable image to USB, verify it, and make the remaining drive capacity useful.

**Windows desktop application · Python + Tkinter · Nexus OS development tooling**

---

## 👋 Why I created it

I could not find a free, open-source tool that matched the particular combination of simplicity, control and workflow I wanted, so I decided to build my own.

My main project is Nexus OS. Developing an operating system means repeatedly preparing boot media, testing a build, collecting results and preparing the next revision.

I wanted a practical tool that would let me:

- Select a Nexus OS image and the intended USB drive.
- Flash the image with clear progress and diagnostics.
- Verify the written data.
- Create and mount a separate data partition in the remaining space.
- Reclaim or reconfigure the drive when I needed it for another test.

Existing open-source imaging tools have valuable capabilities. My motivation was to create an implementation suited to my own development process and bring the operations I needed into one interface.

---

## 🔁 Built with AI assistance, improved through evidence

I used AI to assist with coding, debugging and revising the application. I directed the workflow, tested the results and used the findings to guide the next iteration.

My build–measure–learn process involves more than generating code and checking whether the interface opens. It means repeatedly exercising the actual workflow, capturing screenshots and diagnostic information, identifying the cause of a problem and testing the revision.

**The development process is iterative. A working result emerges through repeated cycles of implementation, observation and correction.**

```mermaid
flowchart LR
    A["BUILD<br/>Implement a focused change"] --> B["MEASURE<br/>Test the workflow"]
    B --> C["LEARN<br/>Review evidence and feedback"]
    C --> A
    D["Screenshots and diagnostics"] --> C
    E["User experience"] --> C
    B --> F["Readback and integrity checks"]

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

### From a working MVP to a more useful tool

The minimum viable product established the core imaging workflow. It provided something real to use, test and improve.

Subsequent learning focuses on practical questions:

- Is the intended drive easy to identify?
- Are destructive actions explained clearly?
- Does the progress display reflect what the application is doing?
- Is a verification failure reported accurately?
- Can the user understand and export the diagnostic information?
- Does a change preserve previously working behavior?

For a disk utility, **minimum viable means a focused feature set with essential safeguards**. It does not mean treating data protection as an optional later improvement.

The same learning loop continues after the first working version. Feedback, failures and observed friction guide the next revision.

---

## ✅ My testing experience

> **In my own use, NEXUS Imaging Studio has completed hundreds of USB flashes without error.**

This is my reported experience on my test bed and with the media and images I have used. It is not an independently audited reliability study or a guarantee for every USB controller, image, computer or storage device.

The strongest next step is to continue recording reproducible evidence: application versions, device identities, image hashes, verification outcomes and diagnostic logs.

---

## 🧰 What the application brings together

The capabilities below were confirmed in the reviewed v3.2.4 source. Source inspection establishes that the implementation is present; it does not replace physical-device testing.

| Capability | Purpose |
|---|---|
| Image flashing | Write a supported image to the selected removable drive |
| Readback verification | Compare written data against the source image |
| Remaining-space data partition | Create, format and mount a usable volume after imaging |
| Drive reclaim/reset | Return media to a reusable storage layout |
| Partition management | Format, delete, extend and manage drive-letter assignments |
| Raw-image backup | Create an image with a SHA-256 digest and acquisition manifest |
| Undelete Lab | Attempt bounded recovery from read-only image files |
| Logical overwrite | Overwrite host-addressable space and verify it by readback |
| Diagnostics and export | Preserve information needed to investigate a result |
| Interface customization | Choose among nine visual themes |

### The workflow that motivated the project

```mermaid
flowchart TD
    A["Select image and removable drive"] --> B["Validate identity, capacity and layout"]
    B --> C["Confirm destructive operation"]
    C --> D["Write image"]
    D --> E["Read back and compare"]
    E --> F{"Verification passed?"}
    F -->|No| G["Report failure and retain diagnostics"]
    F -->|Yes| H["Optionally create a data partition"]
    H --> I["Format, assign a drive letter and mount"]
    I --> J["Review result and safely eject"]

    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style E fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style G fill:#7f1d1d,stroke:#fca5a5,color:#ffffff
    style J fill:#14532d,stroke:#4ade80,color:#ffffff
```

### Making the remaining USB space useful

The application includes an option to **“Create and mount a data partition from remaining space.”**

For supported layouts, it can relocate the backup GPT to the end of the physical drive and create a data partition from available capacity. The default volume label is **NEXUS_DATA**.

The interface offers exFAT, NTFS and FAT32, subject to application and Windows restrictions. The implemented path requires at least 64 MiB of available space and falls back from FAT32 to exFAT above its coded 32 GiB threshold.

This brings boot-media preparation and additional storage setup into one workflow.

---

## 🛡️ Safeguards and verification

The reviewed implementation includes:

- Normal device selection restricted to USB, SD and MMC media, with boot/system-disk exclusions.
- Rechecks of device identity, capacity and bus type.
- Refusal to automatically reacquire a device when identification is ambiguous.
- Locks held through exact readback verification before host storage refresh.
- Persistent readback mismatch treated as a failure.
- Diagnostic logging and bounded recovery history.
- Windows elevation for operations that require administrative access.

The AEGIS recovery logic in this application uses deterministic checks and failure handling. AI-assisted development describes how the application was created; it does not mean a language model autonomously controls the disk operations.

### Important operating boundaries

> **Flashing, formatting, partition deletion and overwrite operations can destroy data. Back up anything important and verify the selected physical drive before proceeding.**

- The strict validated boot workflow requires a target with **512-byte logical sectors**.
- An arbitrary ISO is not automatically suitable for booting from a USB drive.
- Boot success also depends on the image, firmware and target hardware.
- Logical overwrite does not certify controller-level purge or sanitization of remapped flash cells.
- Deleted-file recovery is bounded and cannot guarantee recovery of arbitrary files.
- A live backup may be inconsistent if its source changes during acquisition.
- A “strict forensic” interface label is not external forensic certification.

---

## 🧩 Implementation and contribution

NEXUS Imaging Studio is a **Python/Tkinter Windows desktop application**. The reviewed version uses Python standard-library modules together with Windows disk and storage facilities.

My contribution is the application implementation and the integration of these operations around a repeatable Nexus OS development workflow:

1. Image preparation and verification.
2. Optional use of remaining media capacity.
3. Reclaim, backup and partition-management tools.
4. Diagnostics that support the next debugging cycle.
5. A unified interface shaped through practical testing.

This is an application and workflow contribution. It builds on established operating-system interfaces, storage formats, hashing methods and open-source language/UI components.

The project demonstrates how AI-assisted coding can be combined with hands-on testing and iterative refinement to produce tooling for a specific engineering need.

---

## 📚 Development approach and related research

These sources support the development methodology. They do not benchmark NEXUS Imaging Studio or certify its disk-writing safety.

### 1. Iterative enhancement

**Basili, V. R., & Turner, A. J. (1975).**  
[Iterative Enhancement: A Practical Technique for Software Development](https://www.cs.umd.edu/users/basili/publications/journals/J04.pdf). *IEEE Transactions on Software Engineering, SE-1*(4), 390–396.

Describes beginning with a small working implementation and repeatedly extending, debugging and analyzing it.

**Relevance:** supports developing a complete core workflow, then expanding it through testable increments.

### 2. User-focused design and empirical measurement

**Gould, J. D., & Lewis, C. (1985).**  
[Designing for Usability: Key Principles and What Designers Think](https://research.ibm.com/publications/designing-for-usability-key-principles-and-what-designers-think--1). *Communications of the ACM, 28*(3), 300–311.

Emphasizes early attention to users, empirical measurement and iterative design.

**Relevance:** observing how users select drives, understand warnings and interpret progress can guide interface improvements.

### 3. Continuous experimentation

**Fagerholm, F., Sánchez Guinea, A., Mäenpää, H., & Münch, J. (2017).**  
[The RIGHT Model for Continuous Experimentation](https://orbilu.uni.lu/handle/10993/33062). *Journal of Systems and Software, 123*, 292–305.

Connects product increments, explicit hypotheses, measurement and evidence-informed decisions.

**Relevance:** provides a useful foundation for deciding what each revision should test and what evidence should determine the next change.

### 4. Learning through MVPs

**Khanna, D., Nguyen-Duc, A., & Wang, X. (2018).**  
[From MVPs to Pivots: A Hypothesis-Driven Journey of Two Software Startups](https://arxiv.org/abs/1808.05630). *ICSOB 2018*, 172–186.

Examines how two software startups used MVPs and hypotheses during development, including the incomplete and nonlinear nature of learning.

**Relevance:** a working MVP creates an opportunity to learn; continued testing and feedback are needed to turn that opportunity into useful improvements.

---

## 🙏 Attributions and licensing

NEXUS Imaging Studio relies on the work of:

- **Python and the Python Software Foundation community**
- **Tcl/Tk and Tkinter contributors**
- **Microsoft Windows storage APIs and system utilities**, including relevant PowerShell storage commands and DiskPart

The reviewed source uses standard-library imports; no external pip-package imports were identified.

A project-level license was not included in the reviewed materials. Consult the repository's current LICENSE file for permissions. A license from another NEXUS project should not be assumed to apply here.

Any additional third-party code incorporated into later versions should retain its applicable notices and attribution.

---

## 💬 Help improve the next build

A useful issue report includes:

- Application version and Windows version.
- USB device model, capacity and logical-sector size.
- Image identity and hash, where available.
- The exact operation and reproduction steps.
- Expected behavior and observed result.
- Screenshots and relevant exported diagnostics.

Remove private information before sharing logs or screenshots.

**Build. Measure. Learn. Verify. Refine.**

*Rich Dunbar · NEXUS Emerging Technology*