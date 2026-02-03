# Forgery-Warden

**Forgery-Warden** is an AI-powered system designed to detect forged Proof of Payment (PoP) in Peer-to-Peer (P2P) transactions. It protects users and platforms from "Fake Receipt" scams by analyzing payment screenshots using a multi-layered verification approach.

## Background
In P2P trading (e.g., crypto exchanges), scammers often provide fake payment receipts to trick sellers into releasing assets before actual funds are received. This project implements a defense mechanism inspired by industry best practices and forensic analysis.

*Reference: [Binance Square: Protecting from P2P Scams](https://www.binance.com/zh-TC/square/post/6577465591706)*

## How It Works

The system handles verification through two primary workflows, depending on data availability.

![System Workflow](image.png)

### 1. Deterministic Verification (Database Access)
If access to the payment provider's transaction database is available, verification is straightforward and deterministic.
The system uses **OCR (Optical Character Recognition)** to extract key metadata from the receipt and queries the database:
- **Transaction ID**
- **Amount**
- **Timestamp**
- **Sender / Receiver**
- **Status**

### 2. Probabilistic Verification (AI Forensics)
When direct database access is not possible (e.g., cross-bank transfers), the system employs a sophisticated 3-layer forensic analysis:

#### Layer 1: Image Forensics (Visual Physics)
Analyzes the "physical" integrity of the image file without reading the text.
- **ELA (Error Level Analysis)**: Detects inconsistencies in compression levels to identify patches or edits (e.g., pasted numbers).
- **Template Detection (CLIP / ResNet)**: Extracts image embeddings to detect "Template Farms"—identifying if the receipt matches known fake generator templates used by syndicate scammers.
- **Metadata Check**: Basic EXIF analysis for editing software traces (e.g., Photoshop, Canva).

#### Layer 2: Documentation Forensics (OCR + NLP)
Analyzes the content and logical consistency of the text.
- **Layout Awareness (LayoutLM / Donut)**: Instead of simple regex, we use models that understand spatial layout (e.g., recognizing that the bank logo must be in the top-left).
- **Logical Reasoning (LLM)**: An LLM acts as an auditor to check for logical fallacies.
  - *Example*: If the receipt time is `23:00` but the upload timestamp is `10:00`, the LLM flags the chronological impossibility.

#### Layer 3: Multi-modal Fusion (Cross-Validation)
The final step cross-references visual signals with semantic data.
- **Font & Logo Matching**: Verifies if the font style and logo color match the standard branding of the claimed bank (Visual + Knowledge).
- **Artifact Correlation**: Checks if visual anomalies (e.g., pixel blur) detected by CV models correlate with critical text regions (e.g., the "Amount" field).

## References
- [Binance P2P Scam Guide](https://www.binance.com/zh-TC/square/post/6577465591706)
- [Workflow Implementation Reference](https://ithelp.ithome.com.tw/m/articles/10347138)
