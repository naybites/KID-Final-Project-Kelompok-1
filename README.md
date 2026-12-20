<div align="center">
  <h1>Secure Document Sending System - Group 1</h1>
  <p><strong>Final Project (UAS) for Data Security and Integrity</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Course-Data_Security_and_Integrity-blue?style=flat-square" alt="Course">
    <img src="https://img.shields.io/badge/Program-S1_Data_Science-4B0082?style=flat-square" alt="Program">
    <img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" alt="Status">
  </p>

  <p align="center">
    A small system for sending confidential documents securely, combining AES-GCM encryption, SHA-256 fingerprinting, Ed25519 signatures, and OpenPGP, plus tests against five attack scenarios.
  </p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![OpenPGP](https://img.shields.io/badge/OpenPGP-Kleopatra-0093DD?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)

## Overview

Final project (UAS) for **Data Security and Integrity**, S-1 Data Science, Universitas Negeri Surabaya, Odd Semester 2026/2027.

**Members:**
- Ababil Khoerul Imam (25031554152)
- Bethania Putri Junjungsari N (25031554115)

| Primitive | Role in the system | Property protected |
|---|---|---|
| AES-GCM | Encrypts the document content | Confidentiality and integrity |
| SHA-256 | Document fingerprint | Integrity (change detection) |
| Ed25519 | Group's signature on the document | Authentication and non-repudiation |
| OpenPGP (Kleopatra) | Sends the final report to the lecturer | Confidentiality and authentication |

The document package uses **sign first, then encrypt** (see Part E of the notebook for the reasoning).

## Repository contents

- `docs/` - final report in [PDF](docs/UAS_KID_Kelompok_1.pdf) and [editable Word document](docs/UAS_KID_Kelompok_1.docx).
- `UAS_KID_Notebook_Kelompok1.ipynb` - the full implementation, tests, and results (outputs are kept in the notebook).
- `public_key_Group_1.pem` - the group's Ed25519 **public** key, used by the verifier.
- `public_key_OpenPGP_Group_1.asc` - the group's OpenPGP **public** key, used to verify the signature on the report sent to the lecturer.
- `test_files/` - three simulated test documents (PDF, XLSX, TXT) and the lecturer's public key `kunci_publik_dosen_KID.asc`.
- `requirements.txt` - Python dependencies used by the notebook.
- `.gitignore` - keeps private keys and encrypted outputs out of the repository.

The private keys and their passwords are **not** in this repository.

## How to run

1. Python 3.10+
2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate            # Windows
   source .venv/bin/activate         # macOS / Linux
   python -m pip install -r requirements.txt
   ```

3. Keep the three test files and the lecturer's `kunci_publik_dosen_KID.asc` in the `test_files/` folder next to the notebook.
4. Open `UAS_KID_Notebook_Kelompok1.ipynb` in VS Code, select the `.venv` kernel, and run all cells from top to bottom. You will be asked to create two passwords (private key and package). The notebook creates a `uas_kid/` folder with its results and a new key pair; this folder is not committed.

## Attack scenario results

| # | Attack | Result |
|---|---|---|
| 1 | Reading an encrypted file | Content is unreadable without the key |
| 2 | Changing one byte of an encrypted file | Decryption fails (AES-GCM tag invalid) |
| 3 | Changing a signed document | Signature verification fails |
| 4 | Sending on behalf of another group | Verification with the real public key fails |
| 5 | Changing a document and recomputing its hash | Hash-only check is fooled; signature check still rejects it |

## Verifying a signature (recipient side)

The verifier only needs the sender's public key (`public_key_Group_1.pem`), the document, and its `.sig` file. It returns `valid` (True/False) and a `reason`.

## Challenges completed

- Document version blockchain
- Quantum-ready signing (ML-DSA-65 vs Ed25519 benchmark)
