# OPERATION SHADOW SIGNAL
## Windows Memory Forensics CTF
**Developed by Nana Sei Anyemedu | Property of HIVE Consult**
Difficulty: Intermediate | Total: 100 points | Suggested duration: 90 minutes

Scenario (fictional): A Windows server in a corporate training environment has been flagged for suspected unauthorized remote-access activity. A memory snapshot was preserved before shutdown. As the assigned DFIR investigator, establish the host identity, reconstruct the software footprint, identify artifacts associated with remote-access tooling, and assess the evidence. The scenario is fictional; the supplied memory image is an existing educational dataset.

Evidence: memdump.mem
Tools: Volatility (compatible version), Autopsy, Strings, hex viewer. Work on a copy; do not execute recovered binaries.


Question 1 — System Identification  — 10 points
Examine the environment variables recovered from the memory image. Identify the computer hostname, processor architecture and user domain.

Question 2 — Process Investigation  — 15 points
Examine the running processes and identify the executable associated with process ID (PID) 1800. Determine its parent process ID.

Question 3 — Network Investigation  — 20 points
Identify the process listening on TCP port 8080. Provide the process name, process ID and local IP address.

Question 4 — File Artifact Investigation  — 20 points
Locate the suspicious executable named evil2.exe and recover its complete file path.

Question 5 — User Activity Reconstruction— 20 points
Identify the remote-access toolkit recorded in the Administrator's UserAssist artifacts. Provide its executable name, version and recorded execution count.

Question 6 — Service Investigation  — 15 points
Identify the FTP server service running on the investigated system. Provide its service name, display name and executable path.

Submission: Provide answers, screenshots or physical offsets, tool/method, and a short conclusion. Explain whether the artifacts alone establish execution, remote access, or compromise. Do not infer successful compromise solely from filenames.
Source dataset:challenge questions, scenario and grading developed by Nana Sei Anyemedu for HIVE Consult.
