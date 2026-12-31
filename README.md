# 🤖 AI Multi-Agent Document Intelligence System

An AI-powered **Multi-Agent Document Intelligence System** built using **n8n, LLMs, and AI Agents** that automatically analyzes PDF documents, identifies the document type, routes it to a specialized AI agent, and generates a structured intelligence report.

The system uses a supervisor AI agent to understand the document and delegate tasks to domain-specific agents like Finance, HR, Legal, Research, and Technical specialists.

---

## 🚀 Project Overview

Traditional document analysis requires manual review by domain experts.

This automation creates an AI-powered analysis pipeline where:

1. User uploads a PDF document
2. AI extracts document content
3. Supervisor Agent classifies the document
4. Relevant specialist AI Agent analyzes it
5. Final AI Agent combines insights
6. A structured report is generated automatically

---

## 🏗️ System Architecture
```
PDF Upload
|
↓
Document Extraction
|
↓
Supervisor AI Agent
|
↓
Document Classification
|
↓
Specialized AI Agents
|
├── Finance Agent
├── HR Agent
├── Legal Agent
├── Research Agent
└── Technical Agent
|
↓
Final Synthesis Agent
|
↓
Document Intelligence Report
```

---

# ✨ Features

## 📄 Document Processing

- Upload PDF documents through n8n form
- Extract text automatically
- Analyze document content using AI

---

## 🧠 Supervisor AI Agent

The supervisor agent acts as an intelligent router.

Responsibilities:

- Understand document context
- Identify document category
- Select the correct specialist agent
- Provide analysis instructions

Supported categories:

- Finance Agent
- HR Agent
- Legal Agent
- Research Agent
- Technical Agent

---

# 🤖 AI Specialist Agents

## 💰 Finance Agent

Analyzes:

- Financial statements
- Invoices
- Payments
- Revenue
- Expenses
- Budgets
- Financial risks

Output:

- Financial summary
- Important numbers
- Financial insights
- Risks
- Recommendations

---

## 👥 HR Agent

Analyzes:

- Resumes
- Employee profiles
- Job descriptions
- HR documents

Extracts:

- Education
- Experience
- Skills
- Qualifications
- HR insights

---

## ⚖️ Legal Agent

Analyzes:

- Contracts
- Agreements
- Policies
- Legal documents

Extracts:

- Parties involved
- Clauses
- Obligations
- Conditions
- Risks

---

## 🔬 Research Agent

Analyzes:

- Research papers
- Market reports
- Industry documents
- Business reports

Extracts:

- Findings
- Trends
- Statistics
- Opportunities
- Limitations

---

## 💻 Technical Agent

Analyzes:

- Software documentation
- API documentation
- Technical manuals
- System designs

Extracts:

- Technologies
- Architecture
- Requirements
- Dependencies
- Technical risks

---

# 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| AI Agents | Document Reasoning |
| Groq LLM | Language Model Processing |
| PDF Extraction | Document Parsing |
| Structured Output Parser | JSON Response Formatting |
| JavaScript | Report Generation |

---

# 🔄 Workflow Steps

### Step 1: Upload Document

User uploads a PDF file using n8n form trigger.

---

### Step 2: Extract Content

The PDF is converted into text for AI processing.

---

### Step 3: Supervisor Classification

The supervisor AI determines:

- Document type
- Required specialist agent
- Analysis instructions

---

### Step 4: Specialist Analysis

The selected AI agent performs domain-specific analysis.

---

### Step 5: Result Synthesis

A final synthesis agent combines all insights into a professional report.

---

### Step 6: Report Generation

The final structured intelligence report is displayed to the user.

---

# 📊 Example Use Cases

## Business

- Analyze financial reports
- Review business documents
- Extract insights from reports

## HR

- Resume screening
- Candidate analysis
- Job description analysis

## Legal

- Contract analysis
- Policy review
- Compliance checking

## Technology

- Documentation analysis
- System requirement review
- Technical review

---

# 📂 Project Structure
```
AI-Multi-Agent-Document-Intelligence-System
│
├── README.md
│
├── workflow/
│   └── AI-Multi-Agent-Document-Intelligence-System.json
│
├── screenshots/
│   ├── workflow.png
│   ├── upload_form.png
│   └── sample_report.png
│
└── .gitignore
```
---

# 📸 Screenshots

## Workflow Overview

![Workflow](screenshots/workflow.png)

## PDF Upload Form

![Upload Form](screenshots/upload_form.png)

## Final Intelligence Report

![Final Report](screenshots/sample_report.png)

---

# ⚙️ Setup Instructions

## 1. Clone Repository

```bash
git clone https://github.com/vineetanalytics/AI-Multi-Agent-Document-Intelligence-System.git
```
