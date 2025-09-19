# Customer Feedback Automation Workflow

This repository contains an **n8n workflow JSON file** that automates the process of collecting, classifying, and responding to customer feedback using AI + automation tools.

##  Features

- **Form Submission** → Collects customer details (Full Name, Email/Phone, Country, Feedback).  
- **AI Agent (Google Gemini )** → Automatically classifies feedback into:
  - Complaint  
  - Compliment  
  - Feature Addition Request  
- **Airtable Integration** → Stores all feedback neatly in structured tables.  
- **Slack Notifications** → Sends categorized feedback instantly to the right Slack channels.  
- **Automated Email Response** → Sends personalized confirmation emails to customers.

##  Workflow Overview

```mermaid
flowchart TD
    A[Form Submission] --> B[AI Agent - Gemini + LangChain]
    B --> C{Classification}
    C -->|Complaint| D[Airtable - Complaints Table]
    C -->|Compliment| E[Airtable - Compliments Table]
    C -->|Feature Request| F[Airtable - Feature Requests Table]
    D --> G[Slack - Complaint Channel]
    E --> H[Slack - Compliment Channel]
    F --> I[Slack - Feature Request Channel]
    C --> J[Gmail - Customer Confirmation Email]
