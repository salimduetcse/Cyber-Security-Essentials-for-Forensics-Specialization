# What is digital forensics

    Computer or Digital forensics involves obtaining and analysing digital information for use as evidence in civil, criminal, or administrative cases. 

# Digital Forensics Process

    The Digital Forensics Process is a systematic approach to identifying, collecting, preserving, examining, analyzing, and presenting digital evidence. It helps investigators discover digital evidence while maintaining its integrity and admissibility for legal proceedings.

1. Digital Forensics Lifecycle

![alt text](<images/forensic lifecycle.png>)
| Step | Process | Description |
|:---:|---|---|
| 1 | **Identification** | Identify potential sources of digital evidence, such as computers, mobile devices, servers, networks, and storage media. |
| 2 | **Preservation** | Protect digital evidence from modification, deletion, or unauthorized access. Maintain evidence integrity. |
| 3 | **Collection / Acquisition** | Collect and create forensic copies of digital evidence using appropriate forensic tools and techniques. |
| 4 | **Examination** | Examine collected evidence to extract relevant information, including files, logs, deleted data, and metadata. |
| 5 | **Analysis** | Analyze the extracted information to reconstruct events, identify activities, and establish timelines. |
| 6 | **Documentation** | Document investigation procedures, tools, findings, timestamps, and evidence-handling activities. |
| 7 | **Presentation / Reporting** | Prepare a forensic report and present findings to management, investigators, or a court of law. |

Step 1: Identification
- Identify the incident or security breach.
- Determine potential sources of digital evidence.
- Identify relevant computers, mobile devices, servers, and network systems.
- Define the scope of the investigation.
Step 2: Preservation
- Protect evidence against modification.
- Maintain the Chain of Custody (CoC).
- Record evidence details and timestamps.
- Use write blockers where appropriate.
- Calculate cryptographic hashes (MD5/SHA-256) to verify integrity.
Step 3: Collection / Acquisition
- Create forensic images of storage devices.
- Collect relevant system logs and application logs.
- Acquire mobile device and network evidence where authorized.
- Record acquisition methods and tools.
Step 4: Examination
- Recover deleted files where possible.
- Extract metadata and file information.
- Examine browser history and system logs.
- Identify suspicious files and activities.
Step 5: Analysis
- Correlate evidence from different sources.
- Build event timelines.
- Identify suspicious user activities.
- Investigate malware or unauthorized access.
- Determine the possible cause and impact of the incident.
Step 6: Documentation
- Record every investigation activity.
- Document tools and techniques used.
- Maintain evidence inventory.
- Record hash values and verification results.
- Preserve Chain of Custody records.
Step 7: Presentation / Reporting
- Prepare a structured forensic investigation report.
- Explain findings using clear technical language.
- Present supporting evidence.
- Describe investigation limitations.
- Provide conclusions based on verified evidence.

3. Important Concepts

| Concept | Explanation |
|---|---|
| Digital Evidence | Information stored or transmitted in digital form that may be relevant to an investigation. |
| Chain of Custody | Documented record of evidence collection, transfer, access, and handling. |
| Forensic Imaging | Creating a bit-by-bit copy of a digital storage device. |
| Hash Value | A cryptographic fingerprint used to verify evidence integrity. |
| Write Blocker | A device or mechanism that prevents writing to a storage device during acquisition. |
| Metadata | Data that describes other data, such as timestamps, file size, and author information. |

| Tool | Primary Purpose |
|---|---|
| [Autopsy](https://www.autopsy.com/) | Digital forensic investigation and disk analysis. |
| [The Sleuth Kit](https://www.sleuthkit.org/) | Filesystem and disk image analysis. |
| [FTK Imager](https://www.exterro.com/ftk-imager) | Forensic imaging and evidence acquisition. |
| [Wireshark](https://www.wireshark.org/) | Network traffic analysis. |
| [Volatility](https://volatilityfoundation.org/) | Memory forensics. |
| [ExifTool](https://exiftool.org/) | Metadata extraction and analysis. |
