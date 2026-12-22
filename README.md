# Career Knowledge Base

Everything about me and my projects, in one place, for writing resumes and filling job applications.

| Where | What it holds |
|---|---|
| [ABOUT_ME.md](ABOUT_ME.md) | The only file about me: contact, education, experience, skills, achievements, preferences, work authorization, and open questions |
| [projects/](projects/) | One file per project: what it does, stack, results, limitations |
| This README | Project index: which project fits which kind of role |

**Keep this repository private.** `ABOUT_ME.md` holds my phone number, home address and date of birth.

## Rules for anyone (or any AI) using this

1. Personal facts come only from `ABOUT_ME.md`; project facts only from that project's file. `[FILL]` means unknown: ask, never guess.
2. Quote numbers exactly and keep each project's caveats (simulated, synthetic, not trained, team project).
3. Say "I built" only for work I have confirmed as mine (see the open questions in `ABOUT_ME.md`).
4. Work authorization, salary, availability and legal questions: use the exact value in `ABOUT_ME.md` or ask me.
5. Never submit an application for me.

`Location:` paths inside older project files start with `Desktop\My Projects`. The folder is now `Desktop\Desktop\My Projects (Old)`.

## Projects

### 1. Zillow Zestimate
- Short name: **Zillow**
- File: [projects/zillow_zestimate.md](projects/zillow_zestimate.md)
- Domains: real estate, ML, cloud showcase
- Main technologies: Python, XGBoost, LightGBM, CatBoost, scikit-learn, Optuna, SHAP, FastAPI, Next.js 16, React 19, TypeScript, Tailwind, AWS (Lambda, DynamoDB, S3, SNS, SQS, CloudWatch, Step Functions, SES, Amplify), GCP (Firestore, BigQuery, Cloud Run, Cloud Build)
- Relevant job families: ML Engineer, Data Scientist, Full Stack, Cloud Engineer
- Major skills: stacked-ensemble modelling (CV RMSE 0.0742), feature engineering, batch scoring pipeline, multi-cloud service wiring
- Caveats (from file): live site uses an approximation formula, not the ensemble; no model artifacts committed; synthetic seeded data

### 2. ConvoyMind (TATA Fleet)
- Short name: **ConvoyMind**
- File: [projects/convoymind.md](projects/convoymind.md)
- Domains: logistics, fleet safety, multi-agent simulation
- Main technologies: React 19, TypeScript, Vite, Tailwind 4, Vitest, Playwright, XGBoost -> ONNX, FastAPI, onnxruntime
- Relevant job families: AI Engineer, ML Engineer, Frontend, Full Stack, QA/Automation
- Major skills: simulation engine design, agent arbitration, ONNX model serving with fallback, e2e testing
- Caveats: fully simulated; synthetic training data; MAE 5.14 vs 5.0 target

### 3. ReNotify V1
- Short name: **ReNotify**
- File: [projects/renotify_v1.md](projects/renotify_v1.md)
- Domains: consumer productivity, document AI, reminders
- Main technologies: React 18, TypeScript, Vite, Tailwind, shadcn/ui, Clerk, Supabase (Postgres, Realtime, Edge Functions/Deno), Google Cloud Vision, Gmail API/OAuth, Claude Haiku 4.5, Web Push, Firebase Hosting
- Relevant job families: Full Stack, Backend, AI Engineer (GenAI), Data Engineer (pipeline)
- Major skills: OCR + regex/LLM extraction pipeline, OAuth integration, scheduled sync jobs, realtime UI
- Caveats: RLS effectively open, tokens base64 only, PDFs unsupported, push likely broken

### 4. MetaDebate (Viral Script Debugging Engine)
- Short name: **MetaDebate**
- File: [projects/meta_viral_script_engine.md](projects/meta_viral_script_engine.md)
- Domains: creator economy, RL environments, multi-agent LLM
- Main technologies: Python, Pydantic v2, FastAPI, TRL GRPO, Unsloth, Qwen2.5-7B, sentence-transformers, scikit-learn, Next.js 14, Framer Motion, Docker, HuggingFace Spaces, OpenEnv
- Relevant job families: AI Engineer, GenAI Engineer, ML Engineer, NLP Engineer
- Major skills: RL environment/reward design (10 reward components, anti-gaming), multi-agent debate, curriculum/self-improvement loop
- Caveats: real GRPO run NOT completed; results are placeholder/target

### 5. ForgeML Traffic Congestion Predictor
- Short name: **ForgeML**
- File: [projects/forgeml_traffic_congestion_predictor.md](projects/forgeml_traffic_congestion_predictor.md)
- Domains: transportation, ML, decision support
- Main technologies: Python, pandas, scikit-learn (HistGradientBoosting 93.69% acc, F1 0.9368), Streamlit, Plotly, Folium, FastMCP (4 servers, 22 tools), Supabase, Docker
- Relevant job families: ML Engineer, Data Scientist, Data Analyst, AI Engineer
- Major skills: feature engineering (27 features), model comparison, dashboards, MCP tool servers
- Caveats: random split (optimistic), hand-set corridor factors, rule-based explanations
- Note: file says this is Project 1 on my resume

### 6. Adaptive Layout Engine (flam_vajeeda)
- Short name: **FlamLayout**
- File: [projects/flam_vajeeda.md](projects/flam_vajeeda.md)
- Domains: ad-tech, layout/constraint solving
- Main technologies: TypeScript (strict), React 18, Vite, Vitest (144 tests)
- Relevant job families: Software Engineer, Frontend, Full Stack
- Major skills: algorithm/pipeline design, deterministic scoring, explainability, property/adversarial testing
- Caveats: hand-tuned weights

### 7. CSPM: AEC AI Platform
- Short name: **CSPM**
- File: [projects/cspm_aec_ai_platform.md](projects/cspm_aec_ai_platform.md)
- Domains: architecture/engineering/construction, computer vision, SaaS
- Main technologies: Python, FastAPI, SQLAlchemy/Alembic, PostgreSQL, OpenCV, Shapely, Next.js 16, React 19, Tailwind 4, AWS (Cognito, S3, SQS, Lambda, RDS, CloudWatch, Secrets Manager, SNS), Docker, pytest (270), Vitest (65), LLM providers (Claude/OpenAI/Gemini, optional)
- Relevant job families: Backend, Full Stack, Cloud Engineer, Computer Vision Engineer, Platform Engineer
- Major skills: async CV pipeline, typed command pipeline with validation, versioned audit log, cloud service integration, resilience/observability
- Caveats: only synthetic plans tested; nothing marked VERIFIED

### 8. CrisisOS
- Short name: **CrisisOS**
- File: [projects/crisisos.md](projects/crisisos.md)
- Domains: hospitality safety, emergency response, LLM agents
- Main technologies: React 18, Vite, Tailwind, Framer Motion, Three.js, Canvas, Web Speech API, BroadcastChannel, Firebase Functions, Gemini 2.0 Flash
- Relevant job families: Frontend, Full Stack, AI Engineer
- Major skills: real-time dashboards, 3-agent LLM pipeline with fallback, cross-tab sync, simulation
- Caveats: simulated; scripted comparison numbers

### 9. Crisis Simulator (CrisisCore)
- Short name: **CrisisCore**
- File: [projects/crisis_simulator.md](projects/crisis_simulator.md)
- Domains: emergency response, RL environments
- Main technologies: Python, FastAPI, dataclasses, Docker, Unsloth/TRL (Qwen2.5-3B), pytest (258), vanilla JS dashboard
- Relevant job families: AI Engineer, ML Engineer, Backend
- Major skills: RL environment design, agent hierarchy, curriculum + incident log, unit testing
- Caveats: `train.py` never run; two conflicting reward systems; no results exist

### 10. MetaModEnv (Content Moderation)
- Short name: **MetaModEnv**
- File: [projects/content_moderation_metamodenv.md](projects/content_moderation_metamodenv.md)
- Domains: trust & safety, LLM evaluation
- Main technologies: Python, FastAPI, Pydantic v2, Gradio, MCP (FastMCP), OpenEnv, Docker, uv, HuggingFace Spaces, OpenAI-compatible LLM client
- Relevant job families: AI Engineer, GenAI Engineer, Backend, Python Developer
- Major skills: benchmark/grader design, reward shaping, API design, MCP server
- Caveats: reported scores unverified; nothing trained; file says resume project

### 11. Groww Pulse (code-by-groww)
- Short name: **GrowwPulse**
- File: [projects/code_by_groww.md](projects/code_by_groww.md)
- Domains: fintech, market data, LLM-assisted analysis
- Main technologies: Next.js 15, React 19, TypeScript, Tailwind 4, Supabase (Postgres + RLS), Clerk, Inngest, Gemini, yahoo-finance2, Finnhub, Resend, lightweight-charts
- Relevant job families: Full Stack, Backend, Data Engineer (scheduled ingestion), Software Engineer
- Major skills: background jobs, RLS design, volatility-normalized scoring, data-source reconciliation, email alerts
- Caveats: no test runner; CI missing

### 12. BovineID (Cattle Breed Classifier)
- Short name: **BovineID**
- File: [projects/cattle_breed_classifier.md](projects/cattle_breed_classifier.md)
- Domains: agriculture, computer vision
- Main technologies: Python, Flask, TensorFlow/Keras VGG16, Pillow, Gunicorn, Supabase, HuggingFace Hub, Docker, Render, vanilla JS, Chart.js
- Relevant job families: Computer Vision Engineer, ML Engineer, Python Developer, Full Stack
- Major skills: transfer learning (78.37% top-1 / 92.19% top-5, 41 classes), test-time augmentation, model serving, deployment
- Caveats: validation set = test set; model page text partly describes another training script

### 13. ReachInbox Email Scheduler
- Short name: **ReachInbox**
- File: [projects/reachinbox_email_scheduler.md](projects/reachinbox_email_scheduler.md)
- Domains: backend, distributed job scheduling, email delivery
- Main technologies: Node.js, Express, TypeScript, Prisma, PostgreSQL, BullMQ, Redis (Lua scripts), Elasticsearch, Slack OAuth, React 19, TanStack, Tailwind 4, Docker, Caddy
- Relevant job families: Backend, Full Stack, Software Engineer, Platform Engineer
- Major skills: idempotent delayed-job pipeline, atomic Postgres claim, Redis Lua rate limiting across workers, restart reconciliation, load testing
- Caveats: **repo is private**; load test used SMTP dry-run and is README-reported; no automated test runner; deployment unconfirmed
- Note: `AIxAEC` on GitHub is the same project as **CSPM** (entry 7)

### 14. BLE Asset Tracker
- Short name: **BLETracker**
- File: [projects/ble_asset_tracker.md](projects/ble_asset_tracker.md)
- Domains: IoT, indoor positioning, ML
- Main technologies: Python, FastAPI, scikit-learn, XGBoost, Bleak (BLE), Streamlit, Plotly, vanilla JavaScript, pytest, Playwright
- Relevant job families: ML Engineer, AI Engineer, Data Scientist, Backend, IoT / Embedded-adjacent
- Major skills: leakage-safe evaluation on unseen devices (92.4% room accuracy, 2.07 m mean error), confidence calibration, live signal processing, simulation, honest uncertainty handling
- Caveats: team project; model results come from a public dataset, not the live tracker; two-laptop walk not yet tested; "6G-ready" is design intent only

## Public repos without a project file yet

- [AIxAEC-Production](https://github.com/vajeedashaik/AIxAEC-Production): rebuilt floor-plan platform; used in the Solve Intelligence resume
- [hackacm](https://github.com/vajeedashaik/hackacm) (FairShift): wage and safety cases for shift workers; used in the Solve Intelligence resume
- [Vajeeda-SWYM-Assessment](https://github.com/vajeedashaik/Vajeeda-SWYM-Assessment): storefront with mergeable wishlists
