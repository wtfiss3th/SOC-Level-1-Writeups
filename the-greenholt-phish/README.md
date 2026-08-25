**THE GREENHOLT PHISH — TryHackMe SOC Level 1**

**Category:** Phishing Analysis

**Difficulty**: Easy




**Scenario**

A sales executive at Greenholt PLC has reported a suspicious email received from a known customer. The message raised several red flags: a generic greeting, an unexpected request for a money transfer, and an unsolicited attachment. According to the employee, this behavior does not align with the customer's usual communication style. Concerned that the email may be malicious, the message has been escalated to the SOC (Security Operations Center) for further investigation.

**Objective:** Analyze the provided email sample and determine whether it is legitimate or part of a phishing attempt.

**Tools Used**
-> Mousepad / text editor (for reading raw .eml headers)
-> Virustotal, IP lookup and Mxtoolbox (for checking SPF and DMARC records)

**Analysis**

**Task 1: What is the Transfer Reference Number listed in the email's Subject line?**

First thing I did was opening the challenge.eml file and read the subject line on the top email.


<img width="952" height="367" alt="Transfer Reference Number" src="https://github.com/user-attachments/assets/0757f25c-bf79-45e4-8c02-140a624e0386" />

Answer: blurred in image



**Task 2: What is the display name of the sender?**

<img width="952" height="367" alt="display name" src="https://github.com/user-attachments/assets/03e87d8d-aeae-43f0-b98a-d02762c819ea" />

Answer: blurred in image


**Task 3: What is the sender's email address?**

<img width="952" height="367" alt="senders email" src="https://github.com/user-attachments/assets/9c494b5e-8789-4311-a4bd-82d7f1834349" />

Answer: blurred in image

**Task 4: What email address will receive a reply to this email?**

<img width="952" height="367" alt="reply to" src="https://github.com/user-attachments/assets/aaac59e1-316d-45e6-8897-f812ef681a02" />

Answer: blurred in image

_Note that there's a difference between the sender's email address and the email to receive the reply_


**Task 5: What is the originating IP address of this email?**

For this section I clicked the _view_ button then clicked on _"Message Source"_ to view the raw unformatted version of the email.

<img width="955" height="412" alt="originating IP 1" src="https://github.com/user-attachments/assets/4e1fb74a-bc27-485f-b35a-10844c3bea8f" />



I then scrolled down to where I saw the _Received from_ , followed by an IP address together with email domain of the sender that I had earlier idenified


<img width="701" height="373" alt="originating IP 2" src="https://github.com/user-attachments/assets/08802087-e55d-435d-90c9-4df4c63bb42a" />


Answer: blurred in image


**Task 6: Who is the owner of the originating IP?**

For this task I entered the IP address in an IP lookup tool (WhatIsMyIpaddress) and clicked _GET IP DETAILS_.


<img width="931" height="492" alt="owner originatingIP 1" src="https://github.com/user-attachments/assets/0643e86b-534a-4a7c-8129-a88770912ea7" />



<img width="830" height="475" alt="owner originatingIP 2" src="https://github.com/user-attachments/assets/e441f065-49ba-4934-be31-ca29cff2c84e" />


Answer: blurred in image


**Task 7: Run an SPF record check on the Return-Path domain identified in the email headers. What is the full SPF record for this domain?**

For this task, I took the domain found in the Return-Path header and ran an SPF lookup on it using MXToolbox.

<img width="917" height="387" alt="SPF1" src="https://github.com/user-attachments/assets/74f0ba1e-eab8-4a06-ac37-17696dea612b" />


<img width="698" height="266" alt="SPF2" src="https://github.com/user-attachments/assets/0af00d46-70ae-4cd7-af39-6793f619d233" />


Answer: blurred in image


**Task 8: Perform a DMARC lookup for the Return-Path domain found in the email headers.
What is the complete DMARC record for this domain?**

For this task, I took the domain found in the Return-Path header and ran a DMARC lookup on it using MXToolbox.

<img width="696" height="409" alt="DMARC" src="https://github.com/user-attachments/assets/5917e2bf-3f29-40a7-a2f1-112214e31cac" />


Answer: blurred in image



**Task 9: What is the file name of the attachment found in the email?**

For this task, I used the search bar in the text editor to search for the word 'attachment' within the raw email file and found the name of the attachment.


<img width="703" height="372" alt="attachedfilename" src="https://github.com/user-attachments/assets/3370a033-714a-4e1b-aa0b-54a54aad5f25" />



Answer: blurred in image

**Task 10: Using the sha256sum command, what is the SHA256 hash of the file?**

For this task I first downloaded the attachment and saved it in the Downloads directory. I then opened my terminal and ran the following commands:
1. # cd Downloads -> to navigate into the Downloads directory.
2. # ls -> to list the files and confirm the attachment was present.
3. # sha256sum "file_name" -> to generate a SHA256 hash of the file"

<img width="839" height="405" alt="sha256sum" src="https://github.com/user-attachments/assets/75f5e2ce-113b-4999-ae37-43881e6a32a3" />


Answer: blurred in image


**Task 11: Investigate the file hash from the previous question using VirusTotal (opens in new tab).
What is the attachment's file size in KB (e.g., 122.31 KB)?**

For this task, I entered the SHA256 hash generated in the previous step into VirusTotal to check whether the attachment matched any known malicious file signatures.

<img width="937" height="488" alt="virustotal1" src="https://github.com/user-attachments/assets/73495260-e35d-4777-a96d-1700a707fff7" />


<img width="927" height="508" alt="virustotal2" src="https://github.com/user-attachments/assets/d4c85a75-d9d6-448f-9a28-fa47c2e1c833" />

Answer: blurred in image.


**Task 12: What is the actual file type of the attachment?**

<img width="927" height="508" alt="filetype" src="https://github.com/user-attachments/assets/98f72d86-eda5-4209-8a15-3ed7426e76d2" />



Answer: blurred in image.



# # Indicators of Compromise (IOCs)

| Type | Value | Notes |
|------|-------|-------|
| Originating IP | redacted | Found in "Received from" header, traced via IP lookup |
|Sender email | redacted | Differs from Reply-To address |
| Reply-To email | redacted | Mismatch with sender's email — common phishing red flag |
| Return-Path domain | redacted | Used for SPF/DMARC checks |
| Attachment filename | redacted | Found via keyword search in raw email source |
SHA256 hash | redacted | Generated locally, checked against VirusTotal |
| File type | redacted | Attachment was a .rar archive — a common technique used to evade email security scanning and conceal malicious payloads |



# # MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|-----|--------------|
| Phishing | T1566 | Initial delivery vector used to target the sales executive |
| Spearphishing Attachment | T1566.001 | Malicious file attached to the email as the payload delivery method |


# # Verdict

Based on the header analysis — including a mismatch between the sender's email and Reply-To address, a suspicious originating IP, and the SPF/DMARC record results — combined with the fact that the attachment was a .rar archive (a common technique used to bypass email security scanning and conceal malicious payloads), this email displays multiple established indicators of a phishing attempt rather than legitimate correspondence from the known customer.

# # Key Takeaways

- Reply-To and From address mismatches are a strong, easy-to-check red flag in phishing triage.
- SPF and DMARC records are essential for verifying whether a sending server was actually authorized to send on behalf of the claimed domain.
- File type verification matters — attackers often disguise malicious attachments with misleading extensions or icons, so hash and file-type checks against tools like VirusTotal are a critical step before trusting any attachment.
