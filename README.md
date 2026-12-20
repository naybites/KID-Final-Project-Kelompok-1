# Secure Document Sending System - Group 1

Final project (UAS) for **Data Security and Integrity**, S-1 Data Science, Universitas Negeri Surabaya, Odd Semester 2026/2027.

**Members:**
- Ababil Khoerul Imam (25031554152)
- Bethania Putri Junjungsari N (25031554115)

## Overview
A small system for sending confidential documents securely, plus tests against five simple attack scenarios.

| Primitive | Role in the system | Property protected |
|---|---|---|
| AES-GCM | Encrypts the document content | Confidentiality and integrity |
| SHA-256 | Document fingerprint | Integrity (change detection) |
| Ed25519 | Group's signature on the document | Authentication and non-repudiation |
| OpenPGP (Kleopatra) | Sends the final report to the lecturer | Confidentiality and authentication |

The document package uses **sign first, then encrypt** (see Part E of the notebook for the reasoning).

## Repository contents
- Final report in `docs/`: [PDF](docs/UAS_KID_Kelompok_1.pdf) and [editable Word document](docs/UAS_KID_Kelompok_1.docx).
- `UAS_KID_Notebook_Kelompok1.ipynb` - the full implementation, tests, and results (outputs are kept in the notebook)
- `public_key_Group_1.pem` - the group's Ed25519 **public** key, used by the verifier
- `public_key_OpenPGP_Group_1.asc` - the group's OpenPGP **public** key, used to verify the signature on the report sent to the lecturer
- `test_files/` - three simulated test documents (PDF, XLSX, TXT) and the lecturer's public key `kunci_publik_dosen_KID.asc`
- `.gitignore` - keeps private keys and encrypted outputs out of the repository

The private keys and their passwords are **not** in this repository.

## How to run
1. Python 3.10+
2. Create a virtual environment and install the dependencies:
   ```
   python -m venv .venv
   .venv\Scripts\activate            # Windows
   source .venv/bin/activate         # macOS / Linux
   python -m pip install cryptography pandas openpyxl dilithium-py ipykernel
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
