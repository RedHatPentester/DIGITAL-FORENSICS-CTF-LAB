# OPERATION SHADOW SIGNAL
## Windows Memory Forensics CTF
**Developed by Nana Sei Anyemedu | Property of HIVE Consult**
Difficulty: Intermediate | Total: 100 points | Suggested duration: 90 minutes

Scenario (fictional): A Windows server in a corporate training environment has been flagged for suspected unauthorized remote-access activity. A memory snapshot was preserved before shutdown. As the assigned DFIR investigator, establish the host identity, reconstruct the software footprint, identify artifacts associated with remote-access tooling, and assess the evidence. The scenario is fictional; the supplied memory image is an existing educational dataset.

Evidence: memdump.mem
Tools: Volatility (compatible version), Autopsy, Strings, hex viewer. Work on a copy; do not execute recovered binaries.

1. Evidence integrity (10): Calculate the SHA-256 hash of the memory image.
2. Host identity (10): Recover the hostname and processor architecture from environment-variable artifacts.
3. Operating system (15): Identify the Windows edition, build number and service pack.
4. Virtualization (10): Identify the virtualization platform referenced by system artifacts.
5. Reconnaissance footprint (10): Identify the network scanning software referenced in the environment PATH and provide its installation directory.
6. Remote-access toolkit (15): Identify the suspected remote-access toolkit and version. Recover two distinct absolute Windows paths referencing its executable.
7. Suspicious payload (15): Recover the full path of the suspicious executable named evil2.exe. Identify the two toolkit subdirectories that appear in the same Downloads directory.
8. Exposed service investigation (15): Identify the FTP server software, version and executable name from its recovered path.

Submission: Provide answers, screenshots or physical offsets, tool/method, and a short conclusion. Explain whether the artifacts alone establish execution, remote access, or compromise. Do not infer successful compromise solely from filenames.
challenge questions, scenario and grading developed by Nana Sei Anyemedu for HIVE Consult.
