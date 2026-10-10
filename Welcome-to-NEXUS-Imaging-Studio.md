# Welcome to NEXUS Imaging Studio
### Prepare your boot drive. Verify the result. Keep improving.

**Created by Rich Dunbar using AI-assisted coding and an iterative build–measure–learn process.**

NEXUS Imaging Studio is a Windows desktop utility for preparing and managing removable media. I developed it to support Nexus OS testing: flash a supported image, verify the written data and optionally turn the remaining USB capacity into a mounted data partition.

## 💡 Why I built it

I could not find a free, open-source tool that matched the particular workflow I wanted, so I built my own. The application brings imaging, verification, storage management and diagnostics together in one interface.

In my own testing, it has completed **hundreds of USB flashes without error**. This is my reported experience with my test bed and media, rather than a guarantee for every device or image.

## 🚀 Explore the project

### [Development, features and research →](Development-and-Research)

Read about:

- AI-assisted coding and build–measure–learn development
- The role of an MVP and continued user feedback
- Imaging, readback verification and data partitions
- Backup, recovery and removable-media management
- Safeguards, operating limits and academic references

## 🧰 Core capabilities

| Tool | Purpose |
|---|---|
| Image flashing | Write a supported boot image to removable media |
| Readback verification | Check written data against the source |
| Remaining-space partition | Create and mount an additional data volume |
| Drive management | Reclaim, format and manage partitions |
| Raw backup | Save an image with a SHA-256 digest and manifest |
| Diagnostics | Capture evidence for troubleshooting and improvement |

## 🔁 Built through iteration

```mermaid
flowchart LR
    A[Build] --> B[Test and measure]
    B --> C[Learn from evidence]
    C --> A
    D[Screenshots and diagnostics] --> C
    E[User feedback] --> C
```

A working MVP provides a foundation for real testing. Each cycle helps refine the workflow, improve clarity and address observed problems.

## ⚠️ Before you use it

**Flashing, formatting and partition operations can erase data. Back up important files and verify the selected physical drive.**

Boot compatibility depends on the image and target hardware. An arbitrary ISO is not automatically USB bootable. See the detailed page for supported layouts and operating restrictions.

## 💬 Help improve the next version

Include the application version, Windows version, device details, reproduction steps and relevant screenshots or diagnostics when reporting an issue. Remove private information before sharing.

**Build. Measure. Learn. Verify. Refine.**

*Rich Dunbar · NEXUS Emerging Technology*