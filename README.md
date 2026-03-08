# 🏥 Hospital Management AI Assistant

An intelligent AI-powered chatbot that enables natural language querying of a **Hospital Management PostgreSQL database** using an n8n automation workflow. Ask questions in plain English and get instant, structured results — no SQL knowledge required.

---

## 🚀 Overview

This project is an **n8n workflow** that connects:
- A **Chat Trigger** (conversational UI)
- An **AI Agent** powered by [Groq's LLaMA 3.3-70b](https://groq.com/) language model
- A **PostgreSQL Tool** to execute dynamic SQL queries
- **Simple Memory** for multi-turn conversation context

The AI agent understands natural language questions, generates valid PostgreSQL queries, executes them against the hospital database, and returns human-readable responses.

---

## 🧠 Tech Stack

| Component | Technology |
|---|---|
| Workflow Automation | [n8n](https://n8n.io/) |
| AI Language Model | Groq — LLaMA 3.3-70b Versatile |
| Database | PostgreSQL |
| Memory | n8n Buffer Window Memory |
| Interface | n8n Chat Trigger |

---

## 🗄️ Database Schema

The assistant has access to the following tables:

### `departments`
| Column | Type |
|---|---|
| id | integer |
| name | text |
| floor_number | integer |
| head_doctor_name | text |

### `doctors`
| Column | Type |
|---|---|
| id | integer |
| name | text |
| specialization | text |
| department_id | integer |
| phone | text |
| email | text |
| experience_years | integer |
| available | boolean |

### `patients`
| Column | Type |
|---|---|
| id | integer |
| name | text |
| age | integer |
| gender | text |
| blood_group | text |
| phone | text |
| address | text |
| emergency_contact | text |
| admitted_on | date |
| discharge_date | date |
| status | text (`Admitted`, `Discharged`, `Critical`) |

### `appointments`
| Column | Type |
|---|---|
| id | integer |
| patient_id | integer |
| doctor_id | integer |
| appointment_date | date |
| appointment_time | time |
| reason | text |
| status | text (`Scheduled`, `Completed`, `Cancelled`) |

### `beds`
| Column | Type |
|---|---|
| id | integer |
| bed_number | text |
| department_id | integer |
| bed_type | text |
| is_occupied | boolean |
| patient_id | integer |

### `medicines`
| Column | Type |
|---|---|
| id | integer |
| name | text |
| category | text |
| stock_quantity | integer |
| min_required | integer |
| unit_price | decimal |
| supplier | text |
| expiry_date | date |

### `lab_reports`
| Column | Type |
|---|---|
| id | integer |
| patient_id | integer |
| test_name | text |
| ordered_by | integer (doctor id) |
| ordered_on | date |
| result | text |
| status | text (`Pending`, `Completed`) |

### `billing`
| Column | Type |
|---|---|
| id | integer |
| patient_id | integer |
| total_amount | decimal |
| paid_amount | decimal |
| payment_status | text (`Paid`, `Partial`, `Pending`) |
| payment_mode | text |
| billed_on | date |

---

## ⚙️ Setup & Installation

### Prerequisites

- [n8n](https://docs.n8n.io/getting-started/installation/) (self-hosted or cloud)
- A running **PostgreSQL** instance with the hospital schema loaded
- A **Groq API key** — get one at [console.groq.com](https://console.groq.com/)

### Steps

1. **Clone this repository**
 ```bash
 git clone https://github.com/mohansaidhanekula/postgres_project.git
 cd postgres_project
 ```

2. **Set up your PostgreSQL database**
 - Create the tables listed in the [Database Schema](#️-database-schema) section above
 - Populate with your hospital data

3. **Import the n8n workflow**
 - Open your n8n instance
 - Go to **Workflows → Import from File**
 - Select `postgres.json`

4. **Configure credentials in n8n**
 - **Postgres account**: Add your PostgreSQL host, port, database name, username, and password
 - **Groq account**: Add your Groq API key

5. **Activate the workflow**
 - Toggle the workflow to **Active**
 - Open the **Chat** interface via the Chat Trigger node

---

## 💬 Example Queries

You can ask the assistant questions like:

- *"How many patients are currently admitted?"*
- *"List all critical patients"*
- *"Which doctors are available today?"*
- *"Show me all scheduled appointments for tomorrow"*
- *"Which medicines are below minimum stock?"*
- *"What are the pending lab reports?"*
- *"Show billing summary for patient ID 5"*
- *"How many beds are occupied in the ICU department?"*

---

## 🔄 Workflow Architecture

```
Chat Message
    │
    ▼
 AI Agent (LLaMA 3.3-70b via Groq)
    │         │              │
    │    Simple Memory   Postgres Tool
    │         │              │
    └─────────┴──────────────┘
                   │
              SQL Query Execution
                   │
             Human-readable Response
```

---

## 📁 Project Structure

```
postgres_project/
├── postgres.json          # n8n workflow export file
└── README.md              # Project documentation
```

---

## 🔒 Security Notes

- Never commit your **Groq API key** or **PostgreSQL credentials** to version control
- Use n8n's built-in credential encryption for storing secrets
- The workflow is configured with `availableInMCP: false` — ensure appropriate access controls for production use

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋‍♂️ Author

**Mohan Sai Dhanekula**  
[GitHub](https://github.com/mohansaidhanekula)
