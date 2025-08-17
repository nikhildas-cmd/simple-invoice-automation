
---

# 🧾 n8n Invoice Automation Workflow

Automatically generate professional PDF invoices using **n8n** and **pdflayer API**.
This workflow collects invoice details from a form, calculates totals, generates a styled HTML invoice, converts it to PDF, and delivers it by email (or stores it in cloud storage).

---

## ⚙️ Features

* Collect invoice details using **n8n Form Trigger**
* Auto-calculate subtotal, tax, and total using a **Function Node**
* Generate a clean, branded invoice with modern fonts (HTML Template)
* Convert HTML → PDF using **pdflayer API**
* Deliver invoice via:

  * 📧 **Email** (with PDF attached)
  * 📲 **Telegram** (as document)
  * ☁️ **Google Drive / S3** (store copy automatically)

---

## 📂 Workflow Structure

```mermaid
graph TD;
    A[Form Trigger] --> B[Function: Calculate Totals]
    B --> C[HTML: Styled Invoice Template]
    C --> D[HTTP Request: pdflayer Convert]
    D --> E[Email / Telegram / Drive Delivery]
```

---

## 🚀 Getting Started

### 1. Prerequisites

* [n8n](https://n8n.io) (self-hosted or cloud)
* A free [pdflayer API key](https://pdflayer.com/)

### 2. Import Workflow

* Download the `workflow.json` file from this repo
* In n8n → **Import from File** → select the JSON
* Replace placeholder values with your own (e.g., API key, email credentials)

### 3. Configure pdflayer Node

In the **HTTP Request Node**:

* Method: `POST`
* URL: `https://api.pdflayer.com/api/convert`
* Body Content: `Form-Urlencoded`
* Body Parameters:

  * `access_key` → your API key
  * `document_html` → `{{$json["html"]}}`

### 4. Run the Workflow

* Fill out the invoice form
* Workflow generates a **PDF invoice**
* Automatically delivered to the configured destination 🎉

---

## 🖼️ Example Output

*(Attach a sample generated invoice screenshot here)*

---

## 📜 License

This project is licensed under the **MIT License**.
Feel free to fork and customize it for your own use cases.

---
