---
name: rs-legal-mcp-skill
description: Official Serbia (RS) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.0
author: JurisAtlas
license: MIT
---

# Serbia Legal Research & Multi-Tier Case Law Skill (`rs-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Serbia (RS)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `Rev 1234/2023 or Službeni glasnik RS br. 12/2024`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** Osnovni sudovi (66 Basic Courts), Viši sudovi (25 Higher Courts in first-instance jurisdiction), Privredni sudovi (16 Commercial Courts) & Prekršajni sudovi
   - **Tier 2 — Appellate & Administrative Courts (Apelacioni sudovi):** 4 Apelaciona suda (Beograd, Novi Sad, Niš, Kragujevac), Viši sudovi (appellate jurisdiction), Privredni apelacioni sud & Upravni sud Republike Srbije
   - **Tier 3 — Supreme & Constitutional:** Vrhovni sud Republike Srbije (vrhovni.sud.rs) & Ustavni sud Republike Srbije (ustavni.sud.rs)
   - **Primary Tiered Database:** Pravno-informacioni sistem RS - Baza sudske prakse (pravno-informacioni-sistem.rs) & Portali Apelacionih Sudova (`https://www.pravno-informacioni-sistem.rs/SlGlasnikPortal/sudska-praksa`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
