# AI-Powered Lead Qualification & CRM Routing Engine (Make.com)

An automated lead qualification and CRM routing workflow built in **Make.com** that monitors incoming leads from **Google Sheets**, evaluates lead quality and buyer intent using **OpenRouter (`openai/gpt-4o-mini`)** with structured JSON output and error fallback, and routes leads across **Gmail** and **Google Sheets** based on score thresholds.

## 🎯 Problem Solved
Sales and training teams often spend hours manually reading form submissions, judging lead priority inconsistently, and copying data between sheets. This automation standardizes lead evaluation with a 1–10 scoring system, prevents AI failures from breaking execution via fallback handling, and routes high-intent leads for immediate follow-up while organizing medium and low-score leads into dedicated sheets.

## 🏗 System Architecture

```text
[Google Sheets: Watch Rows (Form Responses 1)]
                   │
                   ▼
[OpenRouter Chat Completion: openai/gpt-4o-mini (JSON Mode)]
    ├── On Error ─► [Resume Fallback: lead_score = 0, Manual review required]
                   │
                   ▼
           [JSON Parser]
     (summary, intent, lead_score, next_action)
                   │
                   ▼
          [Make Basic Router]
            ├── Score >= 8 (High Quality)   ─► [Gmail: Send HTML Lead Alert]
            ├── Score 5–7 (Medium Quality) ─► [Google Sheets: Add Row ("CRM Leads")]
            └── Score < 5 (Low Quality)    ─► [Google Sheets: Add Row ("Archive Leads")]

            ✨ Key Engineering Highlights
Structured JSON Scoring: Evaluates lead details (Name, Email, Company, Job Title, Budget, Message) and returns strict JSON containing summary, intent, lead_score (1–10), and next_action.

Resilient Error Fallback (Resume): Handles AI processing errors gracefully with a fallback JSON payload (lead_score: 0) so routing continues without crashing the scenario.

Score-Based Multi-Route Filtering: Automatically dispatches high-score leads (>= 8) via email alert while logging medium (5–7) and low (< 5) leads into CRM Leads and Archive Leads sheets respectively.

🛠 Tech Stack
Automation Platform: Make.com (us2.make.com blueprint)

AI / LLM Gateway: OpenRouter (openai/gpt-4o-mini, JSON Mode)

Integrations: Google Sheets, Gmail, JSON Parser

📁 Repository Files
Integration Google Sheets.blueprint (3) (1).json — Exported Make.com scenario blueprint with trigger, AI scoring, error fallback, JSON parser, and router filters.

🔒 Security & Configuration
Connect your own Google Sheets, Gmail, and OpenRouter accounts in Make.com after importing the blueprint.

Avoid uploading real customer emails or sensitive personal data in test sheets or sample outputs.
