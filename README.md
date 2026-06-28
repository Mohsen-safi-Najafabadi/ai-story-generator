# 📖 AI Children's Story Generator

An LLM-backed web app that generates safe, personalized children's stories — the user provides the child's name, a friend, and a theme, and the app produces a custom story
with safety and fairness checks.

Built for the **AI Engineering Lab** (University of Passau, 2024).

## ❓ Problem
Generating children's content with an LLM is risky: output must be age-appropriate, follow the requested constraints, and avoid stereotypes. The user can't just type freely into the LLM.

## 💡 How it works
- Web form collects story inputs (child's name, friend, topic) — not a raw LLM prompt box
- Validates input and output to keep stories safe and on-constraint
- User accounts, saved/favorite stories, ratings, and a feedback form
- Checks the influence of the **temperature** parameter on story quality
- Equality safeguards to reduce gender stereotypes

## 🧪 Evaluation
Automated checks verify each generated story includes the required elements (names, theme) and stays logically sound and age-appropriate, plus testing of unsafe inputs.

## 🛠️ Tech Stack
Python · Flask · LLM via REST API · unittest

## ▶️ How to Run
```bash
git clone https://github.com/Mohsen-safi-Najafabadi/ai-story-generator.git
cd ai-story-generator
pip install -r requirements.txt
python app.py
```
> Requires an LLM API endpoint and key — set your own before running.

## 👥 Team
Team project for the AI Engineering Lab (Group 4), University of Passau.
