# Sustainability-News-Agent
A multi-agent, memory-aware sustainability intelligence system that scans trusted news sources, aligns signals to a strategic climate agenda

🧠 Sustainability Intelligence System

A multi-agent, strategy-aware sustainability news scanner built with Google ADK and Gemini

📌 Overview

This project is a multi-agent intelligence workflow that automatically scans trusted sustainability news sources, compares findings against an organisation’s sustainability strategy, and produces clear, actionable recommendations — complete with self-evaluation and long-term memory.

It is designed for nonprofits and NGOs who need fast, reliable insight into climate and sustainability developments without drowning in information.

🚀 Features

Multi-agent architecture

CollectorAgent — gathers sustainability news from trusted domains

StrategyAdvisorAgent — aligns signals with strategic climate priorities

EvaluatorAgent — scores output for relevance, novelty, and actionability

SustainabilityCoordinator — orchestrates the full workflow

Trusted information retrieval

Domain-restricted Google Search (e.g., Reuters, UNEP, EEA, WEF, AP)

Strategy-aligned insight generation
Recommendations are tied directly to the organisation’s sustainability strategy.

Long-term memory

Stores summaries of previous runs

Builds compact context to track trends without exceeding model limits

Observability

LoggingPlugin captures tool calls and reasoning

Evaluation history available for metrics and quality tracking

🧠 Why This Matters

Sustainability organisations struggle with:

Information overload

Low signal-to-noise in news

Lack of strategic filtering

Forgotten reports and repositories

This system solves that by turning raw news into strategy-aligned, actionable intelligence.

🏗 Architecture Diagram

Workflow:
CollectorAgent → StrategyAdvisorAgent → EvaluatorAgent
All orchestrated by SustainabilityCoordinator, with long-term memory and observability layers.

📂 Project Structure
project/
│
├── collector_agent.py
├── strategy_advisor_agent.py
├── evaluator_agent.py
├── coordinator_agent.py
├── memory_manager.py
├── run_pipeline.py
│
└── README.md


(Your structure may vary depending on how you split files.)

▶️ Running the Demo

In a Kaggle Notebook or local environment:

Add your Google API key (via Kaggle Secrets or env variable).

Install Google ADK.

Run the notebook — the root agent will:

Scan trusted sources

Interpret findings against the strategy

Evaluate the output

Log results + update long-term memory

📝 Example Output

The system typically returns:

3–5 key sustainability signals

3–5 recommended next steps

Evaluation metrics, e.g.:

{
  "relevance_to_strategy": 5,
  "novelty_of_insight": 3,
  "actionability_of_recommendations": 4,
  "overall_comment": "Clear, well aligned, provides practical next steps."
}

🛠 Technologies Used

Google Agents Developer Kit (ADK)

Gemini 2.5 Flash Lite

Google Search tool

InMemoryRunner

LoggingPlugin

Python 3.10+

📈 Future Improvements

Add RSS + HTML scraping tools

Chart-based trend visualisation

Deploy as an automated weekly cloud function

Add specialist sub-agents (ESG policy, climate finance, biodiversity)

Integrate source credibility scoring

💡 License

MIT License (or your preferred license)

📬 Contact

Feel free to open an issue or submit a pull request if you'd like to build on this project.
