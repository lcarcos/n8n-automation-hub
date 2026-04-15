# 💰 Smart Invoice Follow-up System

### 🚀 Business Outcome
Reduces delinquency and the collection cycle (**DSO - Days Sales Outstanding**) by automating the dunning process for outstanding invoices, effectively eliminating manual repetitive tasks for the Finance and Operations teams.

### 🛠️ Tech Stack
* **Engine:** n8n
* **Nodes:** HTTP Request (ERP Integration), Cron (Schedule), Conditional Logic, Gmail/Slack API.
* **Complexity:** Medium

### 📋 Key Features
* **Real-time API Monitoring:** Daily automated checks for open and overdue invoices directly from the ERP/Database.
* **Automated Dunning:** Triggering of personalized reminders (Email/WhatsApp/Slack) based on the specific aging of the debt.
* **Internal Escalation:** Automatic notifications and reports for the Accounts Receivable (AR) team when delays reach critical thresholds.
