# IATek CTF Container – Linux Mastery Challenge

## 1. Introduction
This lab focuses on developing practical Linux command-line skills through a Capture The Flag (CTF) challenge. It contains 20 progressive levels designed to improve Linux navigation, file management, user permissions, SSH authentication, network services, and privilege escalation.

## 2. Objectives
- Practice Linux command-line navigation.
- Understand Linux files and directories.
- Discover hidden files and credentials.
- Learn file permissions and ownership.
- Practice SSH authentication and SSH keys.
- Explore network services and port scanning.
- Understand privilege escalation techniques.
- Complete all 20 CTF levels and retrieve the final flag.

## 3. Lab Environment
- **Operating System:** Ubuntu
- **Container Platform:** Docker
- **Challenge:** IATek CTF
- **Challenge Levels:** 20
- **Connection:** SSH
- **SSH Port:** 2222

## 4. Installation and Setup

Install Docker:

```bash
sudo apt update
sudo apt install docker.io -y
```

Pull and run the CTF container:

```bash
sudo docker run -d -p 2222:2222 --name iatek-ctf cyrazil/iatek-ctf
```

Connect to the challenge:

```bash
ssh iatek0@localhost -p 2222
```

Initial credentials:
- Username: `iatek0`
- Password: `iatek0`

## 5. Skills Practiced

| Level | Practical Skills |
|---|---|
| 1–3 | Basic Linux navigation, file handling, hidden files |
| 4–6 | File identification and searching |
| 7–9 | Finding credentials and processing files |
| 10–12 | Text processing, sorting and decoding |
| 13–15 | SSH keys, networking and encrypted communication |
| 16–18 | Port scanning, network communication and file comparison |
| 19–20 | Privilege escalation and final flag |

## 6. Tools and Commands
- `ls` – List files and directories.
- `cat` – Display file contents.
- `find` – Search for files.
- `file` – Identify file types.
- `grep` – Search for specific text.
- `sort` – Sort file contents.
- `diff` – Compare files.
- `ssh` – Connect to remote systems.
- `nmap` – Discover network services.
- `nc` – Communicate with network services.
- `openssl` – Work with encrypted communication.

## 7. Learning Outcomes
After completing this lab, I gained practical experience in Linux administration, command-line operations, file discovery, authentication, network reconnaissance, and privilege escalation.

## 8. Final Result
Successfully completed the IATek CTF challenge and retrieved the final flag.

**Final Flag:** `IATEK-CTF-{KNOWNM4STR3R_W1N1}`

## 9. Conclusion
This lab provided hands-on experience with Linux and cybersecurity concepts through 20 progressive challenges. It improved my ability to investigate files, identify hidden information, troubleshoot authentication, and understand common security techniques.

---
**Author:** Dawit Nigus  
**Lab:** IATek CTF Container  
**Category:** Linux Security | Capture The Flag | Cybersecurity
