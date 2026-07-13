This repository contains a basic ransomware script written in Python, utilizing the Fernet symmetric encryption algorithm from the cryptography library. It is designed to encrypt all files in the current directory (excluding itself) and save an encryption key to a text file. DO NOT USE AGAINST REAL TARGETS WITHOUT PERMISSION AND LEGAL COMPLIANCE.

Features:
Encrypts files using AES-128-CBC with HMAC-SHA256.
Generates a random encryption key upon execution.
Saves decryption key to key.txt.
Recursively targets all files in the script’s directory.
Usage:
Clone this repository: git clone https://github.com/yourusername/ransomware.git
Install dependencies: pip install cryptography
Run the script: python ransomware.py
Decryption:
To decrypt files, modify the script to call decrypt_file() instead of encrypt_file(), passing in your saved encryption key from key.txt.

Legal Notice:
Deploying ransomware against unauthorized systems is illegal and unethical. This project serves educational purposes only-use responsibly within controlled environments.

Disclaimer:
The author disclaims liability for misuse or unintended consequences arising from this code’s use beyond its intended educational scope.

Contributing:
Contributions focusing on security analysis or educational enhancements are welcome. Pull requests must include clear explanations of changes and their purpose.

Last Updated: July 13, 2026*
