# NyayMitra – AI for Bharat
## A WhatsApp-First AI Legal Awareness & Access System 🇮🇳⚖️

NyayMitra is an **AI-powered legal literacy and navigation system** designed to help underserved Indian citizens understand their **basic legal rights, eligibility for free legal aid, and official court documents** — **without providing legal advice**.

This project is built for the **AI for Bharat (Student Track)** and focuses on **accessibility, inclusion, and real-world public impact**, especially for undertrials, first-time litigants, rural citizens, and economically weaker sections.

---

## 📌 Problem Context

India faces a critical gap in legal access and awareness:

- Nearly **76% of undertrial prisoners** belong to economically weaker sections  
- A majority of citizens are unaware of **basic constitutional and procedural rights**  
- Legal documents are written in **complex, formal language**  
- There is roughly **1 legal aid lawyer per 80,000 eligible citizens**

These challenges disproportionately affect citizens in **Bharat (non-metro and rural India)**.

---

## 🎯 Objectives

NyayMitra aims to:

- Improve **legal awareness** among underserved populations  
- Simplify **IPC, CrPC, and key legal procedures** to a 5th-grade reading level  
- Enable **self-checking of free legal aid eligibility** (aligned with NALSA guidelines)  
- Help users understand **court notices and legal documents**  
- Connect users to **verified District Legal Services Authorities (DLSA)**  
- Maintain **strict privacy, neutrality, and non-advisory boundaries**

---

## 🧩 Core Features

- WhatsApp-based conversational interface  
- Legal aid eligibility checker (NALSA-aligned)  
- Simplified explanations of IPC and CrPC sections  
- Court document scanning and explanation (OCR + AI)  
- Nearest DLSA office discovery  
- Personalized “Rights Cards” for common legal situations  
- Multilingual support (Hindi & English)  
- Fallback to human legal aid when required  

---

## 🏗️ System Overview

NyayMitra follows a **modular, scalable, and responsible AI architecture**:

- WhatsApp Business API integration (via Twilio)  
- Backend services for intent classification and query routing  
- Retrieval-Augmented Generation (RAG) for grounded legal responses  
- OCR pipeline for court document understanding  
- Secure session and conversation context management  

Detailed system architecture, data flows, and design decisions are documented in **`design.md`**.

---

## 📂 Repository Structure

```text
.
├── README.md          # Project overview (this file)
├── requirements.md    # Functional & non-functional requirements
└── design.md          # System design and architecture
