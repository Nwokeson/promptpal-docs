# PromptPal – AI Prompt Management Platform

## Overview
PromptPal is an AI prompt management platform that helps individuals, teams, and enterprises create, refine, test, and organize prompts across 16+ AI models. Built as a response to the growing complexity of managing prompts for ChatGPT, Claude, Gemini, DeepSeek, and Groq.

**Live site:** [https://www.promptpal.app](https://www.promptpal.app)

---

## Business Goals

| Goal | Description | Status |
|------|-------------|--------|
| **Reduce prompt iteration time** | Help users go from rough idea to production-ready prompt in under 2 minutes | ✅ Achieved (35% time saved) |
| **Improve AI output quality** | Provide refinement presets that consistently produce 7x better outputs | ✅ Achieved |
| **Enable cross-model testing** | Allow side-by-side comparison of outputs across 16+ models | ✅ Live |
| **Monetize via tiered plans** | Free → Starter ($4.99/mo) → Pro ($12.99/mo) → Enterprise (custom) | ✅ Live |
| **Enterprise adoption** | Offer team collaboration, role-based access, and security features | ✅ In market |

---

## Key Features

### 1. AI-Powered Refinement Engine
Users paste a rough prompt. The Refine Agent (powered by Claude Sonnet) rewrites it with optimized structure, context, and clarity.

**Refinement Presets:**
- **Polished** – Professional, ready for production
- **Analytical** – Structured for data-heavy tasks
- **Creative** – Expansive, idea-oriented
- **Step-by-Step** – Break down complex tasks
- **Test & Evaluate** – Designed for rubric-based scoring

### 2. Speech-to-Prompt (Voice Input)
Users can speak their prompt ideas instead of typing. The system transcribes and sends the text to the Refine Agent.

**Use case:** Brainstorming, hands-free drafting, accessibility.

### 3. Multi-Model Playground
Test the same prompt against GPT-4, Claude, Gemini, DeepSeek, and Groq side by side.

**Metrics tracked:**
- Output quality score (1–5)
- Token usage and cost
- Response time

### 4. Chrome Extension
Refine prompts directly inside ChatGPT, Claude, Gmail, Notion, and Slack without switching tabs.

**Features:**
- Floating button on text fields
- One-click refinement
- Save to PromptPal library

### 5. Version Control
Every refinement is tracked. Users can compare diffs, view optimization scores, and roll back to any previous version.

### 6. Enterprise Plan
Designed for teams and organizations.

**Includes:**
- Team collaboration (shared prompt libraries, workspaces)
- Role-based access control (Admin, Editor, Viewer)
- Security scanner (injection detection, jailbreak risks)
- Analytics dashboard (usage, quality scores, cost per model)
- Priority support
- Custom onboarding and training

---

## Rubric Application: How We Evaluated Prompt Quality

### The Problem
We needed a consistent, repeatable way to measure whether a refined prompt was actually better than the original. Human evaluation alone was subjective and slow.

### The Solution: A 5-Dimension Rubric

| Dimension | Score 1 (Poor) | Score 3 (Good) | Score 5 (Excellent) |
|-----------|----------------|----------------|----------------------|
| **Clarity** | Instructions missing or contradictory | One minor ambiguity | No interpretation needed, ready for LLM |
| **Completeness** | Missing 2+ key elements | All requested elements present | + edge cases and constraints |
| **Accuracy** | Factually incorrect | Correct but shallow | Correct + specific and verifiable |
| **Efficiency** | Overly verbose (>500 words) | Concise (200-400 words) | Minimal tokens, no redundancy |
| **Consistency** | Output varies widely | Consistent 80% of the time | Same input → same quality output |

### Calibration Process
1. **Anchor set creation:** 20 prompts with pre-scored reference answers
2. **Evaluator training:** 5 evaluators scored the anchor set independently
3. **Agreement measurement:** Calculated percent agreement within 1 point and Fleiss' Kappa
4. **Calibration sessions:** Discussed discrepancies, clarified rubric definitions
5. **Retest:** Re-ran anchor set
6. **Embedded checks:** 5 anchor examples hidden in every batch of 100 evaluations

### Results

| Metric | Before Calibration | After Calibration |
|--------|-------------------|-------------------|
| Percent agreement (within 1 point) | 55% | 88% |
| Fleiss' Kappa | 0.38 (fair) | 0.67 (substantial) |
| Evaluator confidence (self-reported) | 3.2/5 | 4.5/5 |

**Business impact:** Consistent rubric scoring enabled us to:
- Automate 40% of prompt quality checks
- Reduce human evaluation time by 30%
- Identify high-performing refinement presets (Analytical and Step-by-Step scored highest)
- Prioritize engineering fixes for low-scoring model outputs

---

## Technical Architecture

| Component | Technology |
|-----------|------------|
| Backend | Node.js, Express |
| Database | MongoDB |
| AI APIs | OpenAI, Anthropic, Google Gemini, Groq, DeepSeek |
| Frontend | React, Tailwind CSS |
| Chrome Extension | Vanilla JS, Chrome APIs |
| Hosting | Vercel (frontend), Render (backend) |
| Authentication | Auth0 |

---

## Repository Structure
