# 🧾 AI-Powered Billing & Invoice Automation Using n8n

An AI-powered billing and invoice automation workflow built using **n8n, Google Gemini 2.5 Flash Lite, and Google Sheets**. This project automates invoice record generation by processing client and service details, calculating billing information, and storing generated invoice records in Google Sheets.

## 📌 Project Overview

Billing and invoice management often involves repetitive administrative tasks such as collecting client details, calculating taxes and discounts, assigning invoice numbers, setting payment deadlines, and maintaining invoice records.

To simplify this process, I developed an automated invoicing workflow using n8n and an AI Agent.

The workflow monitors a Google Sheets document for newly added billing records. When a new entry is detected, the Invoicer Agent processes the client information, generates the required invoice details, performs the configured calculations, and automatically stores the generated invoice record in a separate Google Sheets tab.

The main objective is to reduce manual effort, streamline billing operations, and demonstrate how AI agents can be integrated into everyday business processes.

## ⚙️ How the Workflow Works

**Workflow Architecture:**

Google Sheets Trigger → Invoicer AI Agent → Google Sheets (Generated Invoices)

### 1. Google Sheets Trigger – Input Data Collection

- Configured a Google Sheets Trigger to monitor the `Logs` worksheet.
- Set the trigger to detect newly added rows.
- Captures the billing information required to generate an invoice.

**Input fields:**
- Client Name
- Service
- Email
- Amount
- Discount

### 2. Invoicer AI Agent – Intelligent Invoice Processing

- Integrated an AI Agent using Google Gemini 2.5 Flash Lite.
- Configured a system prompt to process the incoming billing information.
- Instructed the agent to generate invoice details and perform the required calculations.
- Configured invoice numbering with the `ORIONCON` prefix.
- Provided instructions to generate unique invoice numbers.

### 3. Automated Invoice Calculations

The AI Agent is configured to prepare the following invoice information:

| Invoice Field | Configuration |
|---|---|
| Invoice Number | Generated identifier starting with ORIONCON |
| Invoice Date | Current date |
| Due Date | 7 days after invoice date |
| Taxes | 18% of the amount |
| Discount | Provided discount percentage |
| Total Amount | Amount − Discount + Taxes |

### 4. Google Sheets – Invoice Record Management

- Integrated Google Sheets with the Invoicer Agent as an available tool.
- Configured the agent to append generated invoice details to the `Generated Invoices` worksheet.
- Mapped the generated output fields to their respective spreadsheet columns.
- Maintains structured invoice records for further tracking and management.

**Output fields include:**
- Invoice Number
- Client Name
- Email
- Invoice Date
- Due Date
- Service
- Amount
- Taxes
- Discount
- Total Amount

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini 2.5 Flash Lite | AI model for invoice processing |
| AI Agent | Processes billing information and prepares invoice details |
| Google Sheets | Stores input billing data and generated invoice records |
| System Prompt | Defines invoice generation rules and calculation instructions |

## ✨ Key Features

- **Automated Invoice Generation:** Processes new billing entries without requiring manual invoice preparation.
- **AI-Powered Processing:** Uses Google Gemini to interpret client and service information.
- **Invoice Number Generation:** Generates invoice identifiers using a predefined prefix.
- **Automated Date Assignment:** Sets invoice dates and calculates payment due dates.
- **Tax Calculation:** Applies the configured 18% tax rate.
- **Discount Handling:** Processes the discount information provided in the input.
- **Automated Data Entry:** Stores generated invoice details in Google Sheets.
- **Workflow Automation:** Connects data collection, AI processing, and invoice record management into one workflow.

## 💼 Business Applications

This automation workflow can be useful for:

- Small businesses managing regular client billing.
- Consulting firms generating service invoices.
- Freelancers managing client payments.
- Administrative teams handling repetitive invoicing tasks.
- Businesses looking to streamline billing operations.
- Organizations maintaining structured invoice records.

## 📂 Repository Structure

```text
AI-Billing-Invoice-Automation/
│
├── README.md
├── Billing-and-Invoice-Agent.json
└── .gitignore
```

## 🚀 How to Import and Run the Workflow

1. Download the workflow JSON file from this repository.
2. Open your n8n workspace.
3. Import the JSON workflow.
4. Connect your Google Sheets account.
5. Configure the Google Sheets Trigger with your input spreadsheet.
6. Select your `Logs` worksheet.
7. Configure your Google Gemini credentials.
8. Connect the Google Sheets output tool to your `Generated Invoices` worksheet.
9. Verify the input and output column mappings.
10. Activate the workflow and test it by adding a new billing record.

**Note:** You must configure your own Google Sheets document and API credentials. The exported workflow does not contain the original account credentials or spreadsheet access.

## ⚠️ Important Implementation Notes

- The workflow is configured to generate invoice records in Google Sheets; PDF invoice creation and automatic email delivery are not included.
- The AI Agent is instructed to generate unique invoice numbers, but a separate existing-invoice lookup and uniqueness validation step should be added before production use.
- The discount is supplied as a percentage. Its conversion into a monetary discount should be verified before using the total amount for actual billing.
- The configured tax rate and invoice calculations should be reviewed against applicable business and tax requirements.

## 🎯 Project Objective

To demonstrate the practical application of AI agents and workflow automation in business operations by automating repetitive invoicing activities, processing billing information, performing configured calculations, and maintaining structured invoice records.

## 👩‍💻 Developed By

**Ramya Achar**

Interested in Data Analytics, Artificial Intelligence, AI Agents, and Business Process Automation.

---
⭐ If you find this project interesting, feel free to explore the workflow and its implementation!
