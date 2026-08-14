# 🏥 SmartClaim Agentic AI — Your Health Your Responsibility

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![PDF.js](https://img.shields.io/badge/PDF.js-In--Browser%20Parsing-red)](https://mozilla.github.io/pdf.js/)
[![Languages](https://img.shields.io/badge/Indic%20Voice%20AI-6%20Languages-138808)](#-multilingual-voice-ai-engine)
[![Theme](https://img.shields.io/badge/Theme-India%20Tricolor-FF9933)](#-design-system)

**An Autonomous Multi-Agent AI System for Real-Time Health Insurance Claim Adjudication, Policy Analysis, and Multilingual Voice Narration.**

[✨ Key Features](#-key-features) • [🚀 Quick Start](#-quick-start) • [📑 Sequential Workflow](#-sequential-document-verification-workflow) • [🔍 Policy Explainer](#-upload-insurance-policy-explainer--comparator) • [🗣️ Multilingual Voice](#-multilingual-voice-ai-engine) • [🏗️ Architecture](#%EF%B8%8F-system-architecture)

---

</div>

## 📌 Problem Statement & Overview

Health insurance claim settlement in India has traditionally been complex, opaque, and fraught with unexpected deductions:
- **Hidden Room Rent Cappings & Proportionate Deductions**: Exceeding single private AC room tariffs triggers proportionate deductions across nursing, surgery, and doctor consultations.
- **Ambiguous Non-Payable Medical Expenses**: Syringes, gloves, admin charges, and non-medical items are often disallowed without clear explanation.
- **Complex Policy Jargon**: Policyholders struggle to understand waiting periods (30-day initial, 24-month specific surgery, 36-month pre-existing conditions) and copayments.
- **Language Barriers**: Most insurance portals only communicate in English, leaving vernacular language speakers uninformed.

**SmartClaim Agentic AI** solves this by offering an autonomous, in-browser AI system that:
1. Sequentially verifies **real medical and hospital documents** (PDFs, images).
2. Adjudicates billing line items against policy clauses with **100% mathematical precision**.
3. Explains deductions and settlement breakdowns in **6 Indian Languages** (**English, Telugu, Hindi, Kannada, Tamil, Malayalam**) with **native Indic voice narration and number pronunciation**.
4. Analyzes **any uploaded insurance policy** and recommends the **Top 2 to 3 best insurance policies in India** to choose from.

---

## ✨ Key Features

### 1. 📑 Sequential Step-by-Step Document Verification
Users submit required claim documents sequentially; each document is verified by an autonomous AI agent before unlocking the subsequent step:
- **Step 1: Health Insurance Policy Schedule** — Parses Sum Insured, Cumulative Bonus, Room Rent limit (e.g. Single Private AC / 1% SI), Copayment (0% Nil Co-pay), and Pre-existing disease (PED) clauses.
- **Step 2: Hospital Discharge Summary** — Extracts ICD-10 medical diagnostic codes, procedure details (e.g. *Bilateral Total Knee Replacement*), admission/discharge dates, and treating doctor.
- **Step 3: Itemized Final Hospital Bill** — Parses every line item (Bed charges, OT charges, Surgeon fees, Pharmacy, Consumables), identifies non-payable items, and enforces tariff caps.
- **Step 4: Diagnostic & Pharmacy Reports** — Validates pre-op investigations (X-rays, blood profiles, MRI), cross-checks pharmacy bills against the doctor's prescription.
- **Step 5: Autonomous AI Verdict & Settlement Summary** — Generates approved payout, itemized deductions table, and policy clause references.

### 2. 🛡️ Verification Upload Guard & Zero Dummy Data
- Prevents false or mock verifications. Clicking "Verify Document" on an empty step triggers a prominent localized alert (*"⚠️ Please upload your document first!"* / *"దయచేసి ముందుగా పత్రాన్ని అప్‌లోడ్ చేయండి!"*), shakes the dropzone with a red warning animation, and speaks the prompt in the active language.
- Real document verification runs directly on uploaded files with client-side PDF text extraction.

### 3. 📄 Upload & Understand Any Health Insurance Policy (Policy Explainer)
- Upload any health policy certificate, renewal schedule, or brochure (PDF/Image).
- The AI automatically extracts and explains:
  - 🎯 **What is this policy for?**: Target beneficiaries, covered hospitalizations, daycare surgeries, ICU, AYUSH, and ambulance cover.
  - 💳 **How much you need to pay?**: Exact annual premium payable (with 18% GST), monthly EMI cost breakdown (~₹1,183/mo), and 0% copay confirmation.
  - 📜 **Policy rules & clauses**: Room rent limits, 30-day initial waiting period, 24-month specific surgery waiting period (Cataract, Hernia, Joint Replacements), and 36-month PED clause.
  - 🛡️ **Inclusions, Major Exclusions & AI Suitability Score** (e.g., 96/100).
- 🏆 **AI Best Policy Comparator**: Automatically compares your uploaded policy against India's leading health insurers (*HDFC ERGO Optima Secure*, *Care Supreme*, *Niva Bupa ReAssure 2.0*, *Star Health*, *Tata AIG*) and displays the **Top 3 Best Alternative Policies to Choose**.
- 🔊 **Dedicated Voice Speaker Button**: Reads the complete policy analysis and recommendations aloud in the user's active language.

### 4. 🔍 "Explain in Detail" Deep NLP Model Analysis
- Deep NLP breakdown into 4 structured analytical cards:
  1. **📜 Policy Clause Breakdown**: Exact terms from Clauses 4.1, 4.2, and 5.3 governing the claim.
  2. **🧮 Exact Mathematical Calculation**: Line-by-line arithmetic for billed amount, package discounts, non-payables, and net approved payout.
  3. **💳 Out-of-Pocket Liability**: Zero hidden surprises; displays non-medical deduction items.
  4. **🚀 Next Action Steps**: Fast-track TPA settlement guidance.

### 5. 🗣️ Multilingual Voice AI Engine
- Real-time voice narration across **6 Languages**:
  - 🇬🇧 **English**
  - 🇮🇳 **Telugu (తెలుగు)**
  - 🇮🇳 **Hindi (हिन्दी)**
  - 🇮🇳 **Kannada (ಕನ್ನಡ)**
  - 🇮🇳 **Tamil (தமிழ்)**
  - 🇮🇳 **Malayalam (മലയാളം)**
- **Native Indic Number Pronunciation**: Translates numeric figures into native language words (e.g., `₹1,53,250` $\rightarrow$ *"ఒక లక్ష యాభై మూడు వేల రెండు వందల యాభై రూపాయలు"*, `18%` $\rightarrow$ *"పద్దెనిమిది శాతం"*).
- **Natural Clause Chunker**: Prevents audio cut-offs before full stops by splitting on natural sentence boundaries with a 50ms smooth audio queue buffer.

### 6. 🎨 India Tricolor Premium Design System
- Modern aesthetic inspired by the Indian National Tricolor:
  - Deep Navy Blue (`#0b1a30` / `#1b355a`)
  - Vibrant Saffron (`#ff7700` / `#ff9933`)
  - Emerald Green (`#107e3e` / `#138808`)
  - Clean Pearl White (`#ffffff` / `#f4f7fb`)
- Built-in **Light / Dark Mode** theme switcher with instant CSS token variables.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[User Document Upload: PDF / Image] --> B[Client-Side In-Browser PDF.js Extractor]
    B --> C[Agentic Text Accumulator & Preprocessor]
    
    subgraph Multi-Agent AI Adjudication Engine
        D[Policy Schedule Agent: Room Caps, Sum Insured, Waiting Periods]
        E[Discharge Summary Agent: ICD-10 Diagnosis, Length of Stay]
        F[Hospital Billing Agent: Line-Item Tariffs, Non-Payables]
        G[Diagnostic & Pharmacy Agent: Prescription Cross-Check]
        
        D --> H[Deterministic Mathematical Adjudication Engine]
        E --> H
        F --> H
        G --> H
    end
    
    C --> D
    C --> E
    C --> F
    C --> G
    
    H --> I[Final Settlement Verdict Card]
    H --> J[Itemized Line-Item Deductions Table]
    H --> K[Deep NLP 4-Card Reasoning]
    H --> L[Top 3 Best Insurance Comparator Engine]
    
    subgraph Indic Multilingual Speech Engine
        M[Natural Clause Chunker & Sanitizer]
        N[Indic Number-to-Words Transliteration Engine]
        O[Multi-Channel Audio Queue Synthesizer]
        
        M --> N --> O
    end
    
    I --> M
    K --> M
    L --> M
    O --> P[Interactive Real-Time Voice Narration in 6 Languages]
```

---

## 💻 Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Structure** | Semantic HTML5, ARIA Accessibility Tokens |
| **Styling** | Vanilla CSS3 (CSS Custom Properties, Glassmorphism, Responsive Grid/Flexbox, Keyframe Animations) |
| **Logic & AI** | Modern Modular JavaScript (ES6+), Regex Tokenizers, Deterministic Claim Engine |
| **PDF Extraction** | [PDF.js (v3.11.174)](https://mozilla.github.io/pdf.js/) — 100% In-Browser Document Processing |
| **Voice AI & TTS** | Web Speech API, Google Translate Indic Audio Engine, Custom Natural Clause Chunker |
| **Theme Engine** | Dynamic CSS Data-Attribute Switcher (`data-theme="india-light"` / `data-theme="dark"`) |

---

## 🚀 Quick Start & Local Setup

No complicated build tools or Node.js backend required! The application runs directly in any modern browser.

### Option 1: Run with VS Code Live Server
1. Clone the repository:
   ```bash
   git clone https://github.com/kovvurumansoor/SmartClaim-Agentic-AI.git
   cd SmartClaim-Agentic-AI
   ```
2. Open the directory in **VS Code**.
3. Right-click on `index.html` and select **"Open with Live Server"**.

### Option 2: Run with Python HTTP Server
```bash
# Python 3.x
python -m http.server 8080
```
Open your browser at `http://localhost:8080`.

### Option 3: Run with Node `npx serve`
```bash
npx serve .
```

---

## 📋 Included Sample Test Cases

For instant testing without uploading files, click any of the sample quick-fill pills:

| Sample Case | Patient & Diagnosis | Total Billed | Approved Payout | Deductions | Key Clauses Tested |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Kulkarni Knee Surgery** | Aditya R. Kulkarni (Bilateral TKR) | ₹1,53,250 | ₹1,53,250 (100%) | ₹0 (Discounted) | Single AC room eligibility, implant cap compliance |
| **2. Sharma Appendectomy** | Priya Sharma (Acute Appendicitis) | ₹80,000 | ₹74,500 | ₹5,500 | Non-payable consumables (Gloves/Sanitizer/Admin) |
| **3. Patel Angioplasty** | Rajesh Patel (CAD - PTCA Stent) | ₹2,20,000 | ₹2,08,000 | ₹12,000 | NPPA Stent ceiling pricing, 30-day initial waiting |
| **4. Rao Cataract Daycare** | Sunita Rao (Daycare Phaco) | ₹45,000 | ₹40,000 | ₹5,000 | Daycare procedure list (586+ procedures), Monofocal IOL |

---

## 📂 Project Structure

```
SmartClaim-Agentic-AI/
│
├── index.html          # Main Application Page (Header, Stepper, Explainer, Advisor, Voice UI)
├── styles.css          # India Tricolor Design System, Responsive Media Queries & Animations
├── app.js              # Multi-Agent Workflow, PDF Extraction, Adjudication, & Multilingual TTS
├── README.md           # Comprehensive Documentation & Architecture Guide
└── .gitattributes      # Git Repository Configurations
```

---

## 🛡️ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ for Indian Healthcare & Insurance Transparency  
**SmartClaim Agentic AI — Your Health Your Responsibility**

</div>
