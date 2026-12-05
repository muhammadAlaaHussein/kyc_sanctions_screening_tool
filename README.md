# 🔍 KYC & Sanctions Screening Tool

[[https://img.shields.io/badge/python-3.8%2B-blue](https://img.shields.io/badge/python-3.8%2B-blue)]
[[https://img.shields.io/badge/database-SQLite-lightgrey](https://img.shields.io/badge/database-SQLite-lightgrey)]
[[https://img.shields.io/badge/license-MIT-green](https://img.shields.io/badge/license-MIT-green)]
[[https://img.shields.io/badge/status-active-success](https://img.shields.io/badge/status-active-success)]

A Python-based **Know Your Customer (KYC)** and **Sanctions Screening** CLI application built with a relational SQLite backend. Designed to simulate core Customer Due Diligence (CDD), watchlist screening, bilingual Arabic/English name matching, and risk-based scoring workflows used in AML/Compliance operations.

---

## 🎯 Key Compliance & Technical Features

- **Bilingual Name Normalization & Fuzzy Matching:** Supports both **Arabic** (alef/hamza unification, yaa/taa marbuta normalization, diacritics removal) and **English** (title stripping, punctuation cleanup) using multi-metric fuzzy matching (`SequenceMatcher`, partial ratio, and token-sort ratio with configurable thresholds).
- **Watchlist & Sanctions Screening:** Screens customer records against structured sanctions lists (`OFAC`, `UN`, `EU`, `UK`, `AU`, `CA`) and logs exact, partial, and fuzzy matches.
- **Automated Risk Scoring Engine:** Calculates a 0–100 customer risk score based on configurable compliance rules:
  - Sanctions Match: `+100` (Partial Match: `+50`)
  - Politically Exposed Person (PEP) Indicator: `+30`
  - High-Risk Jurisdiction: `+25`
  - Unusual ID Pattern: `+20`
- **Relational Database & Audit Trail:** Stores customers, addresses, contacts, sanctions entries, screening results, match details, and an `audit_log` table with foreign-key integrity.
- **Reporting & Data Export:** Generates structured screening summaries and exports records for compliance review.

---

## 🗄️ Database Architecture (SQLite)

The schema (`database.py`) initializes seven interconnected tables:
1. `customers` — Core KYC profile, ID details, PEP flag, risk category, and KYC status.
2. `addresses` — Residential, business, and mailing addresses linked via `customer_code`.
3. `contacts` — Customer email, phone, and contact channels.
4. `sanctions` — Watchlist entities with bilingual names, aliases, IDs, and list sources.
5. `screening_results` — Screening outcomes (`CLEAR`, `CLEAR_WITH_WARNING`, `REVIEW_REQUIRED`, `REJECTED`), risk scores, and reviewer notes.
6. `sanction_matches` — Granular field-level match scores (name, DOB, nationality, ID).
7. `audit_log` — Timestamped trail of system and screening actions.

---

## ⚡ Quick Start

### Prerequisites
- Python 3.8 or higher
- `pip` (Python package manager)

### Installation & Run
```bash
# Clone the repository
git clone https://github.com/muhammadAlaaHussein/kyc_sanctions_screening_tool.git

# Navigate to project directory
cd kyc_sanctions_screening_tool

# Install dependencies
pip install -r requirements.txt

# Run the application
python kyc_screening.py
```

---

## 📂 Project Structure

```text
kyc_sanctions_screening_tool/
├── kyc_screening.py   # Main CLI application & screening workflow
├── database.py        # SQLite schema, sample sanctions loader & CRUD operations
├── utils.py           # Arabic/English normalization, fuzzy matching, risk & reporting utilities
├── config.py          # Thresholds, risk weights, PEP indicators & high-risk country lists
└── requirements.txt   # Python dependencies
```

---

## ⚠️ Disclaimer

All sanctions entries, customer profiles, and screening scenarios included in this repository use **synthetic/sample data** created strictly for educational, portfolio, and demonstration purposes.

---

## 👤 Author

**Muhammad A. Hussein**  
Email: muhammadalaa.rt@gmail.com  
LinkedIn: [linkedin.com/in/muhammad-alaa-](https://www.linkedin.com/in/muhammad-alaa-/)
