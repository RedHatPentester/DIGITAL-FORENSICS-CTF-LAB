# **HOSPITAL | Operation Critical Care**

**SAHAD HOSPITAL | SH-ICT-2026-014 | 14 December 2026**

## **INCIDENT OVERVIEW**

At 05:42 UTC administrative exports could no longer be opened. Pharmacy reported a similar failure at 05:44. ICT isolated SH-REC-07 at 05:50. Determine what happened, preserve evidence and recover the records.

## **INVESTIGATION INSTRUCTIONS**

Open `HOSPITAL_UPDATED.E01` in FTK Imager or Autopsy. Verify the image SHA-256 against the value below before examination. Export AFFECTED in full to a working folder. Examine EMAIL (five full EML messages and an email index), BROWSER, LOGS, INCIDENT and RESEARCH.

In this revised training edition, email addresses use the `@sahad.hospital.com` domain. Original message narratives and recorded authentication results have been retained. Treat references to earlier domain differences in the message text as historical scenario details, not proof of a difference between the current address domains. Evaluate the available evidence collectively.

**All evidence is simulated. No actual malware or patient care information.**

## **E01 IMAGE VERIFICATION — SHA-256**

**HOSPITAL_UPDATED.E01**

```
885edb2acb3252e8377c1de10ee64c179b5e983b4356d96a74d8d071738069c9
```

## **QUESTIONS**

1. What does the ransom notice claim? Give amount, deadline and warning.

2. Identify the suspicious vendor message. Examine the full sender address, display name, recorded SPF, DKIM and DMARC results, attachment and discrepancies with the approved vendor ticket. Explain why a shared email domain alone does not establish authenticity, and distinguish the current headers from claims in the message body.

3. Correlate the email with browser history and downloads. Does this prove causation?

4. Why hash originals and work on copies?

5. Identify the intended ransomware family and documented variant using two indicators.

6. Build a UTC timeline from suspicious mail to isolation. Distinguish witness observations from endpoint logs.

7. Research the historical public AES key for the .fun variant and cite the source.

8. Recover all six specimens with RECOVER.PS1 and verify their SHA-256 hashes against the original source hashes below.

9. Find the marker in WITNESS.DOCX; explain why the two post-incident documents are retrospective specimens.

10. Join recovered patient, invoice and pharmacy records by `encounter_id`. Count rows, report total billed, paid and outstanding in GHS, identify encounters without a pharmacy record.

11. Compute total allowed outbound bytes to 198.51.100.73. Does this establish patient-data theft?

12. Explain operational impact and propose incident response, privacy assessment, backup validation and clinical continuity steps.

**Property of Hive Consult. Developed by Nana Sei Anyemedu.**

## **ORIGINAL SOURCE SHA-256**

The following reference hashes are unchanged and apply to the six original, recovered specimens, not the E01 container.

**WITNESS.DOCX**
```
1412de24d36a71155852a7c9aebf7597040be3e92dc0d5f38c7832d4e51726af
```

**DOWNTIME.PDF**
```
bf18768d7aa4e58e9f587b0514ab5a4b3bb67c3d3c2ef7a2fdca57286310ccef
```

**LABREP.PDF**
```
63d2bcc1a203fd6c055bdb91f0f0e412df39929924d1d9a699aaf6be8cc90978
```

**PHARMACY.CSV**
```
595bc681dabbeec3ea1f43f68b4f8a0504c985c4272a0ce49b3f134299c07536
```

**BILLING.CSV**
```
6fd4aa70bc32affa50c558ed5153032fd498070838cf71b60fb2671d63816b8c
```

**PATIENTS.CSV**
```
0adc24eee244a50f0c6e79c97ddc523c1986f0bf339af63937fc623fc76e533b
```

**Property of Hive Consult.**

**Developed by Nana Sei Anyemedu.**
