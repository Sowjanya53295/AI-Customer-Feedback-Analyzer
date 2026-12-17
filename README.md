# AI-Powered Customer Feedback Analyzer & Escalation System

An AI-powered workflow automation project built using **n8n, Google Gemini, Google Sheets, and Gmail** to analyze customer feedback, classify customer issues, and send automated escalation alerts.

## 🚀 Project Overview

This project automates customer feedback analysis using Generative AI.

Customers submit their name, email, rating, and feedback through an online form. Google Gemini analyzes the feedback, identifies its sentiment, categorizes the issue, assigns a priority, and determines whether escalation is required.

The results are automatically stored in Google Sheets. If escalation is required, an email notification is sent through Gmail.

## ⚙️ Workflow

1. **Form Trigger:** Collects customer details and feedback.
2. **Google Gemini:** Analyzes feedback using AI.
3. **Structured Output Parser:** Formats the AI response into structured JSON.
4. **Google Sheets:** Stores customer details and AI-generated results.
5. **IF Node:** Checks whether escalation is required.
6. **Gmail:** Sends an email alert when escalation is required.

## ✨ Key Features

- Automated customer feedback collection.
- AI-powered sentiment analysis.
- Feedback categorization.
- Priority classification (Low, Medium, High).
- AI-generated feedback summaries.
- Conditional escalation using IF logic.
- Automated email notifications.
- Centralized feedback tracking using Google Sheets.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-based feedback analysis |
| Google Sheets | Data storage |
| Gmail | Email notifications |
| JSON | Structured AI output |

## 🔄 Workflow Logic

**Customer Feedback → AI Analysis → Structured Output → Google Sheets → IF Condition → Gmail Alert (if escalation is required)**

- If escalation is `true`, an email alert is sent.
- If escalation is `false`, the feedback is stored without an escalation email.

## 🧪 Testing

The workflow was tested with different customer feedback scenarios:

- Negative feedback about a damaged product and unresolved customer support issue.
- Positive feedback about product quality, delivery, and packaging.
- Negative feedback about receiving the wrong product.

The workflow successfully generated AI analysis, stored the results in Google Sheets, and used conditional logic to determine whether an escalation alert should be sent.

## 💡 Key Learnings

- Integrating Generative AI into n8n workflows.
- Prompt engineering.
- Structured Output Parsing.
- JSON data handling and mapping.
- Conditional workflow execution.
- Connecting third-party applications.
- Building practical AI automation solutions.

## 🔮 Future Enhancements

- Duplicate feedback detection.
- Human approval for escalation handling.
- Dynamic email recipients based on issue category.
- Feedback analytics dashboard.
- Improved AI classification and validation.

## 👩‍💻 Author

**Mandadapu Sowjanya**

GitHub: [Sowjanya53295](https://github.com/Sowjanya53295)

---

⭐ If you find this project useful, feel free to explore the repository!
