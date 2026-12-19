Eating Well

Eating Well is privacy-first edge AI: a photo, text, or spoken meal description returns nutrition values and an activity suggestion based on state, metabolism, weather, and environment, with a food diary — no telemetry collected by design.
More than 150 people have tried it since it was shared across educational, professional, and social channels.

Why privacy-first

What an AI system can process is not always what it needs to process. Eating Well was built to answer a personal health question without turning the person asking it into a data source: no usage telemetry is collected, so there are no deployment dashboards or interaction logs to report. That absence is the design working as intended, not a missing feature.

Architecture overview

The repository implements a modular Python and SQLite pipeline (app.py, engine.py, database.py, tracker.py, and local eating_well.db persistence) designed around local-first execution, typed schema validation, and minimal data retention.

Research context

Eating Well is the first system built by Joseph Olumide and part of the research program of AWARE AI Research Lab, which investigates human-centered multimodal sensing and compute allocation (AWARE) and human-accountable reasoning control and escalation (HELM).
• AWARE — AI, But Why? Issue #001: https://olushegsolumide.substack.com/p/ai-but-why-001-why-does-ai-over-allocate
• HELM — AI, But Why? Issue #002: https://olushegsolumide.substack.com/p/ai-but-why-002-why-does-an-ai-agent

Author

Joseph Olumide (HRM King Joseph) — Founder & Research Lead, AWARE AI Research Lab.
