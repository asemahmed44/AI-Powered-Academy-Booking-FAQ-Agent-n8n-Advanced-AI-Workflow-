# AI-Powered-Academy-Booking-FAQ-Agent-n8n-Advanced-AI-Workflow-
An autonomous AI Agent built in n8n designed to manage an educational academy's operations. It handles customer inquiries about professional training courses (such as smart home automation technologies like HDL Buspro, KNX, and Zigbee), searches a semantic knowledge base, and schedules course bookings using custom tools.

---

## 🎯 Problem Solved
Educational institutes and academies spend significant manual hours answering repetitive inquiries about course outlines, dynamic schedules, prerequisites, and pricing. Additionally, coordinating registration across calendar tools and spreadsheets introduces administrative bottlenecks.

This workflow deploys a fully conversational **AI Booking Agent**:
1. **Semantic Knowledge Retrieval:** Integrated with a Vector Store to answer technical questions about course contents and academy structures from a static corpus.
2. **Autonomous Tool Calling:** Automatically executes database or calendar insertions when a qualified customer expresses intent to enroll or book a seat.
3. **Conversational Memory:** Holds multi-turn dialog context to guide prospects from initial curiosity to final booking without losing track of user choices.

---

## ⚡ Agent Architecture
   [ Prospect Inquiry via Telegram ]
                   ↓
        [ n8n AI Agent Executor ]
                   ↓
 ┌─────────────────┼─────────────────┐
 ↓                 ↓                 ↓
[Context Memory] [Supabase Vector] [Booking Tools]
(Session Data)   (Course Details)  (Event Creation)
└─────────────────┬─────────────────┘
↓
[ Dynamic Text Response ]


---

## 🔧 Tech Stack
| Tool | Role |
| :--- | :--- |
| **n8n Advanced AI** | Agent orchestration, memory routing, and programmatic tool execution |
| **OpenAI (GPT Models)** | The reasoning engine for classifying user intent and tool mapping |
| **Supabase Vector Store**| Semantic data retention for course documents, curricula, and FAQ sheets |
| **Google Calendar / DB** | Target ecosystem linked to the agent's active booking tools |
| **Telegram Bot API** | Direct user interface for prospects chatting with the academy |

---

## 📋 Core Capabilities & Instructions
* **📚 Smart Academic Guardrails:** Powered by precise system prompts that contextualize the academy's branding, course listings, levels (Basic vs. Advanced), and strict pricing schemas.
* **📅 Booking Event Tool:** Allows the agent to query target slots and trigger instant data commits once essential fields (Name, Email, Course Interest) are retrieved from the text thread.
* **🧠 Long-Term Window Buffer:** Retains historical chat contexts across explicit session boundaries to prevent looping answers.

---

## 🚀 Setup Instructions

### Prerequisites
* n8n instance (Self-hosted or Cloud) with **Advanced AI** nodes enabled.
* OpenAI API Key for running the language and embeddings models.
* Supabase instance with vector extensions (`pgvector`) configured.
* Telegram Bot Token generated from BotFather.

### Steps to Deploy
1.  **Import:** Download and import `Academy_Booking_AI_Agent.json` into your n8n workspace.
2.  **Configure Models & Triggers:** Input your secure credentials into the Telegram Trigger, OpenAI Chat Model, and Embeddings nodes.
3.  **Vector Store Connection:** Set up your database parameters inside the Supabase Vector Store node and upload your target course syllabus data.
4.  **Tool Customization:** Adjust the internal logic inside the `Create Event` tool to link directly with your spreadsheet array or booking registry.
5.  **Run:** Open up your chat interface and test the pipeline's responsiveness to custom academic intent scripts.

---

## 📁 Repository Structure
```bash
academy-booking-ai-agent/
├── Academy_Booking_AI_Agent.json   # The clean n8n advanced AI agent file (Import this)
├── agent-architecture-preview.png   # Visual screenshot of the AI canvas setup
└── README.md                        # Project documentation
👤 Author
Asem Ahmed — AI Automation Engineer
