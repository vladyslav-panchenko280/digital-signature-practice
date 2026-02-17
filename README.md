# Digital Signature Practice

A comprehensive hands-on guide to learning digital signatures and secure email communication using GPG and FlowCrypt. This project provides step-by-step instructions for generating cryptographic keys, managing digital signatures, and implementing encrypted email communication in a practical, real-world scenario.

## Running the Jupyter Notebook

### About the Notebook

The `digital-signature-practice.ipynb` notebook contains 9 comprehensive sections:

1. **Install GPG Suite** - Set up the encryption toolkit for macOS
2. **Generate Key** - Create a cryptographic key pair (public and private keys)
3. **Export Public Key** - Share your public key for signature verification
4. **Export Private Key** - Secure your private key for signing operations
5. **Install FlowCrypt** - Add the Chrome extension for email encryption
6. **Initial Setup of FlowCrypt** - Import your keys into the extension
7. **Check Gmail Integration** - Verify FlowCrypt works with your Gmail
8. **Send Encrypted and Signed Email** - Send a secure message
9. **Receive and Decrypt Messages** - Receive and respond to encrypted emails

Each section includes practical demonstrations with screenshots and includes a detailed conclusion summarizing the key learnings about digital signatures and secure communication.

### Prerequisites

- Python 3.x
- Jupyter Notebook

### Installation

1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```
   This creates an isolated Python environment for this project, preventing dependency conflicts with other projects.

2. Activate the virtual environment:
   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   This installs Jupyter and ipykernel within the virtual environment.

   Or install them individually:
   ```bash
   pip install jupyter ipykernel
   ```

## Exporting the Notebook

You can export the Jupyter notebook to various formats (PDF, DOCX, HTML) for sharing and documentation purposes. Manual export steps are recommended as they provide better control over formatting and ensure all content renders correctly.

### Prerequisites for Export

Install additional dependencies for document conversion:
```bash
pip install -r requirements.txt
brew install pandoc
playwright install chromium
```

### Export to PDF

```bash
jupyter nbconvert --to webpdf digital-signature-practice.ipynb
```

This creates `digital-signature-practice.pdf`.

### Export to DOCX

```bash
jupyter nbconvert --to html digital-signature-practice.ipynb
pandoc digital-signature-practice.html -o digital-signature-practice.docx
```

This creates `digital-signature-practice.docx`.

### Export to HTML

```bash
jupyter nbconvert --to html digital-signature-practice.ipynb
```

This creates `digital-signature-practice.html`.
