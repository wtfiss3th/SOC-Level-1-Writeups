## Snapped Phish-ing Line — TryHackMe SOC Level 1

**Category**: Phishing Analysis

**Difficulty**: Easy

 ## **Scenario**:

As a member of the IT department at SwiftSpend Financial, you are responsible for assisting employees with technical concerns. What initially appeared to be a routine day quickly escalated when multiple employees across different departments reported receiving a suspicious email. Several users noted unusual characteristics in the message, and unfortunately, some had already submitted their credentials and were no longer able to access their accounts. With the potential for a wider compromise, the incident has been escalated for investigation. Your task is to analyze the available evidence, determine the scope of the attack, and uncover how the adversary operated.

**Objectives**:
- Analyze the provided email samples to identify key artifacts
- Investigate phishing URLs to understand redirection
- Retrieve and examine the phishing kit used in the attack
- Use CTI tools to gather intelligence on the adversary
- Analyze the phishing kit to uncover additional indicators


## Task 1: Begin reviewing the emails in the phish-emails folder on your desktop.Which individual received the email regarding a Quote for Services Rendered?

To identify the recipient of this email, I reviewed the 'To' field in the email header.


<img width="902" height="389" alt="receiver" src="https://github.com/user-attachments/assets/d7f11d8c-2dd2-43c1-acdc-c43ea22e8988" />

Answer: Blurred in image

## Task 2: What email address was used by the adversary to send the phishing emails?

To identify the sender's email, I reviewed the email address under the 'From' field in the email header.



<img width="902" height="389" alt="sender" src="https://github.com/user-attachments/assets/daa6ff57-7d84-4f84-93aa-44ad02eb1bfa" />


Answer: Blurred in image


## Task 3: Investigate the attachment in the email addressed to Zoe Duncan. What is the root domain of the redirection URL found within the file?

For this task I first opened the attachment and navigated to the "Access Document" where I found the attached redirection link.


<img width="900" height="392" alt="URL1" src="https://github.com/user-attachments/assets/822a61f3-0ce8-4c3e-9677-b4dc952ee890" />


Upon clicking the redirection link found within the attachment, the browser attempted to connect to a server, which failed to load. The root domain was identified from the address shown in the browser's connection error message.


<img width="932" height="420" alt="rootdomain2" src="https://github.com/user-attachments/assets/f2287322-06a9-4963-981d-43e59e008f16" />

Answer: Blurred in image

## Task 4: Open the attachment in your VM web browser.Which company is the login page impersonating?

Based on the reference to 'office365' observed within the attachment's redirection path, the login page appears to impersonate a Microsoft-branded service.

Answer: Microsoft

## Task 5: Let’s check if the attacker left any files exposed on the same website. Navigate to the /data directory. What is the name of the archive file?

I navigated to the /data directory by appending /data to the root domain in the browser's address bar. This revealed an exposed directory listing, indicating that directory indexing had been misconfigured on the server, which allowed the underlying files and folders to be viewed directly.


<img width="899" height="386" alt="archivefile" src="https://github.com/user-attachments/assets/901d1b8e-9114-40ef-a5d9-e5b332349672" />


Answer: Blurred in image


## Task 6: Download the phishing kit archive to your virtual environment.Using the sha256sum command, what is the SHA256 hash of the file?

For this task I first downloaded the attachment and saved it in the Downloads directory. I then opened my terminal and ran the following commands:

1. # cd Downloads -> to navigate into the Downloads directory.
2. # ls -> to list the files and confirm the attachment was present.
3. # sha256sum "file_name" -> to generate a SHA256 hash of the file"



<img width="545" height="349" alt="sha256hash" src="https://github.com/user-attachments/assets/eabc5adf-63d2-40d5-8d14-4528d0bdcb7b" />


Answer: Blurred in image

## Task 7: Investigate the file hash from the previous question using VirusTotal (opens in new tab). Aside from phishing, what other threat category is assigned to the ZIP archive?


I entered the hash of the file into VirusTotal to check its reputation. The scan results showed that 31 out of 64 security vendors flagged the file as malicious. Under the 'Threat categories' section, in addition to phishing, a second threat category was assigned to the archive, indicating the file also exhibits characteristics consistent with another class of malware beyond simple credential phishing


<img width="958" height="432" alt="virustotal1" src="https://github.com/user-attachments/assets/00406969-2474-40a6-a01d-ac4395db52b9" />


<img width="957" height="433" alt="category" src="https://github.com/user-attachments/assets/93741f06-1ac3-439a-8c7a-e188b07680ec" />


Answer: Blurred in image

## Task 8: Review the VirusTotal Details page for the phishing kit. How many files are contained within the archive?

<img width="957" height="433" alt="containedfiles" src="https://github.com/user-attachments/assets/4ec6a392-2165-4736-b932-39320ac315b7" />




<img width="947" height="421" alt="totalfiles" src="https://github.com/user-attachments/assets/5a86f47a-50ff-476d-984f-61d443942264" />


## Task 9: Let’s see if the attacker has exposed any captured credentials. Navigate to the /data/Update365/ directory and investigate the log file. What is the email address of the user who submitted their credentials more than once?

I accessed the /data/Update365/ directory by appending the folder path to the root domain in the browser's address bar, which revealed a directory listing containing log.txt and an office365/ folder. I then opened log.txt to review its contents.


<img width="900" height="378" alt="logs" src="https://github.com/user-attachments/assets/d0249324-a893-483d-a2e3-e1765682a5eb" />


Upon reviewing the log file, one email address appeared in multiple separate entries, each with matching credentials (Invoice2023!), indicating the same user submitted their information more than once — likely due to retrying the fake login page after an initial failed or redirected attempt


<img width="903" height="362" alt="michael1" src="https://github.com/user-attachments/assets/19f4deed-1f55-40c3-aa91-8711a30dc4c0" />

<img width="836" height="359" alt="michael2" src="https://github.com/user-attachments/assets/3f340ecd-05c8-4e4a-a410-180031b48407" />

Answer: Blurred in image

## Task 10: Extract the phishing kit archive and locate the submit.php file. What email address is used by the adversary to collect compromised credentials?

I extracted the phishing kit archive and navigated to ~/Downloads/Update365/office365/Validation/ to locate submit.php. Upon opening the file, I searched for the keyword 'send' to locate the variable responsible for forwarding captured credentials, which revealed the email address used by the adversary to collect compromised credentials.

<img width="663" height="438" alt="pathtophp" src="https://github.com/user-attachments/assets/78591638-20f9-44c6-a2b2-9515d3dc31fe" />


<img width="666" height="426" alt="advesaryemail" src="https://github.com/user-attachments/assets/3fde2a63-8a99-42ed-834a-9770b0e0c014" />

Answer: Blurred in image.

## Task 11: Return to the phishing URL and locate the flag.txt file. Using CyberChef (opens in new tab) to decode the flag, what is the secret value?
For this task, I manually appended /office365/flag.txt to the URL in the browser's address bar and pressed Enter, which displayed the encoded contents of the file. I then copied this value into CyberChef and applied a decoding recipe (Base64 decode followed by Reverse), which revealed the secret flag value.


<img width="891" height="447" alt="base64 1" src="https://github.com/user-attachments/assets/7b4f663d-b791-418f-9461-58affd8b41c3" />

<img width="951" height="493" alt="base64 2" src="https://github.com/user-attachments/assets/3a148011-3e04-494d-9ae4-18fd23e273b4" />
