# HubCredo Outreach - AI Reasoning

## Overview

This automation **scores and qualifies potential client companies for HubCredo using advanced AI reasoning**. It reads company data from a Google Sheet, uses xAI Grok (with GPT-5.2 fallback) plus Tavily web search to deeply analyze each company, determining if they're a service-based agency (ideal client) or a product company (skip). It scores them on service alignment, market positioning, technology stack, and scale, generates personalized cold email intros, identifies pain points, and writes all analysis back to the sheet. It then triggers a sub-workflow to find decision-makers at qualified companies.

## How It Works

```
Manual Trigger -> Read Sheet -> Filter Unprocessed -> Loop in Batches -> AI Agent (Grok/GPT-5.2 + Tavily) -> Score & Analyze -> Update Sheet -> Trigger People Finder
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Manual Trigger"] --> B["Google Sheets\nRead company list"]
    B --> C["Filter Unprocessed"]
    C --> D["Loop in Batches of 10"]
    D --> E["AI Agent\nGrok + GPT-5.2 + Tavily"]
    E --> F["Google Sheets\nUpdate scores + analysis"]
    F --> G["Trigger People Finder\nSub-workflow"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style E fill:#3D5A80,color:#fff
    style F fill:#4A6D7C,color:#fff
    style G fill:#274C36,color:#fff
```

### AI Analysis Output

For each company, the AI produces:
- Service alignment score (0-30), market positioning score (0-25), technology score (0-25), scale score (0-20)
- Total score (0-100) with HOT/WARM/MEDIUM/COLD priority
- Agency vs product company classification
- HubCredo and ColdIQ similarity scores
- Pain point analysis (primary, secondary, tertiary)
- Personalized cold email intro
- ICP fit analysis with strengths and gaps
- Recommended action (PROCEED/RESEARCH/SKIP)

## Integrations

- **xAI Grok (grok-4-fast-reasoning)** - Primary AI reasoning engine
- **OpenAI (GPT-5.2)** - Fallback AI with web search
- **Tavily** - Web research for company analysis
- **Google Sheets** - Company data and analysis output
- **Apollo.io** - People search (via HTTP Request node, separate flow)

## Setup

1. Import `hubcredo_outreach_AIReasoning.json` into your n8n instance.
2. Update credentials for xAI Grok, OpenAI, Tavily, Google Sheets, and Apollo.
3. Update the Google Sheet document ID.
4. Activate and run manually to process companies.
