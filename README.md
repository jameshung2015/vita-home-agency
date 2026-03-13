[English](README.md) | [中文](README-zh.md)

# 🏡 Vita Home Agency: Transform Your Smart Home into an Agent Center

> **From "Control Center" to "Agent Center"** - Traditional smart homes focus on device control. Vita Home Agency shifts the paradigm to task accomplishment and family management through specialized AI agents.

## 🚀 Vision & Core Value Proposition

The future of the smart home isn't just turning on lights or adjusting the AC—it's about managing the cognitive load of a household. Vita Home Agency brings specialized AI skills directly into your private environment, ensuring your family's data remains an asset, not an exposure.

### Why Vita Home Agency?

*   **Reduce Mental Load:** Let agents remember the school event next week, or automatically restock household consumables.
*   **Bridge the Generational Gap:** Provide a simple voice interface for the elderly while the agent behind the scenes handles complex tasks like medical appointments and bill payments.
*   **Privacy First:** Built with OpenClaw in mind, ensuring your family's sensitive data (habits, health, schedules) stays within your local network.
*   **Leverage Demographic Trends:** Address the growing need for digital caregiving and educational assistance in modern households.

---

## 🎭 The Home Agent Roster

Our initial roster of specialized home agents addresses core pain points in modern family life:

### 🎓 Campus Notice Synchronizer (`home-campus-notice-synchronizer.md`)
**The Pain Point:** Parents missing crucial school announcements, homework reminders, or fee deadlines in noisy class group chats.
**The Solution:** Automatically extracts notifications from WeChat/DingTalk groups, deduplicates them, generates calendar events, and reminds the family to prepare necessary materials.
**Integrations:** OpenClaw (message scraping), Google Calendar / Apple Reminders API.

### 🥗 Family Dietitian & Logistics (`home-family-dietitian.md`)
**The Pain Point:** Expired fridge items, meal planning fatigue, and repetitive purchasing of household consumables.
**The Solution:** Recommends recipes based on family health data (e.g., body fat scale readings, activity levels) and automatically compares prices on fresh food platforms to restock inventory.
**Integrations:** Gemini Vision (fridge analysis), Delivery Platform APIs, Notion (inventory).

### 🗣️ Bilingual Shadowing Tutor (`home-bilingual-shadowing-tutor.md`)
**The Pain Point:** Lack of an authentic speaking environment and parents lacking time to correct pronunciation in real-time.
**The Solution:** Automatically fetches daily news/educational videos from YouTube based on interests, segments them for shadowing practice, and provides AI-driven pronunciation assessment.
**Integrations:** YouTube Transcript, Azure Speech (multi-language assessment), OpenClaw (video download).

### 🚗 Cabin-Home Integration Sentry (`home-cabin-home-sentry.md`)
**The Pain Point:** Disconnect between the vehicle cabin and home status (e.g., not knowing if the kids are home while driving back from work).
**The Solution:** Proactively pushes home status briefings to the car's infotainment system (e.g., "The kids have arrived and started their robot lesson").
**Integrations:** Home Assistant (HA), Vehicle API, OpenClaw (status aggregation).

---

## ⚡ Quick Start & Integration

Vita Home Agency leverages the robust conversion and installation tools from [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents).

### Step 1: Generate Integration Files

First, convert the raw `.md` agent definitions into formats compatible with your preferred tool (OpenClaw, Claude Code, Cursor, etc.).

```bash
./scripts/convert.sh
```

*(You can also target a specific tool, e.g., `./scripts/convert.sh --tool openclaw`)*

### Step 2: Install the Agents

Run the interactive installer to deploy the generated agents to your system's AI tools.

```bash
./scripts/install.sh
```

### Supported Platforms

*   **OpenClaw** (Recommended for Home Privacy) -> `~/.openclaw/agency-agents/`
*   **Claude Code** -> `~/.claude/agents/`
*   **GitHub Copilot** -> `~/.github/agents/`
*   **Cursor** -> `.cursor/rules/`
*   **Aider, Windsurf, OpenCode, Qwen Code, and Gemini**

See the `scripts/` directory for full conversion capabilities.

---

## 📜 License

MIT License - Use freely, commercially or personally. Attribution appreciated but not required.
