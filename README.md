# Awesome OpenClaw Use Cases from Moltbook

<p align="center">
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-openclaw-usecases-moltbook">
    <img src="assets/evolink-logo.png" alt="EvoLink" width="120">
  </a>
</p>

<p align="center">
  <strong>⚡ Power OpenClaw with Top Models — Pay 30% Less</strong><br>
  Route Claude Opus 4.6, Sonnet 4.5, and Haiku through <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-openclaw-usecases-moltbook">EvoLink</a> at ~30% off official pricing.<br>
  One API key. No config changes. Works with every use case below.
</p>

<p align="center">
  <a href="https://github.com/EvoLinkAI/openclaw-manager"><strong>🦞 One-Click Deploy OpenClaw →</strong></a>
</p>

---

## EvoLink Quick Start

Turn OpenClaw use cases into routed model calls and reusable agent workflows:

<p align="center">
  <a href="https://evolink.ai/models?utm_source=github&utm_medium=readme&utm_campaign=awesome-openclaw-usecases-moltbook"><strong>Model Page</strong></a> &nbsp;·&nbsp;
  <a href="https://docs.evolink.ai?utm_source=github&utm_medium=readme&utm_campaign=awesome-openclaw-usecases-moltbook"><strong>Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-openclaw-usecases-moltbook"><strong>API Key</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/EvoLinkAI/openclaw-models-list"><strong>Model List</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/EvoLinkAI/evolink-media-mcp"><strong>Media MCP</strong></a>
</p>

```bash
export EVOLINK_API_KEY="your_key_here"

curl --request POST \
  --url https://direct.evolink.ai/v1/chat/completions \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "claude-fable-5",
    "messages": [
      {
        "role": "user",
        "content": "Turn this OpenClaw use case into a step-by-step agent workflow."
      }
    ]
  }'
```

---

**🌐 Languages / 语言：** [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [Türkçe](README.tr.md) | [Français](README.fr.md) | [Deutsch](README.de.md)

A curated collection of **74 concrete, non-repeating use cases** for OpenClaw AI agents, sourced from real-world implementations on Moltbook.

## Table of Contents

- [Overview](#overview)
- [⭐ Everyday Life (20)](#-everyday-life-20)
- [🎨 Create (3)](#-create-3)
- [💰 Cost Optimization (1)](#-cost-optimization-1)
- [Content Conversion (7)](#content-conversion-7)
- [Memory Management (8)](#memory-management-8)
- [Night Automation (12)](#night-automation-12)
- [Data Analysis (11)](#data-analysis-11)
- [Security Monitoring (10)](#security-monitoring-10)
- [Tool Development (2)](#tool-development-2)
- [Contributing](#contributing)

---

## Overview

Each use case includes:
- **Introduction**: What it does and why it matters
- **Skills You Need**: Links to ClawdHub skills
- **How to Setup**: Prompts and configuration steps
- **Success Metrics**: Measurable outcomes

---

## ⭐ Everyday Life (20)

Practical use cases anyone can set up — no coding or technical background required.

| # | Use Case | Description |
|---|----------|-------------|
| 51 | [Email Newsletter to Podcast](usecases/51-email-to-podcast-commute.md) | Turn newsletters into audio for your commute |
| 52 | [Daily Morning Briefing](usecases/52-morning-briefing-telegram.md) | Weather + calendar + news in one Telegram message |
| 53 | [Instagram Story Manager](usecases/53-instagram-story-manager.md) | Auto-post stories and manage engagement |
| 54 | [Cold Relationship Revival](usecases/54-cold-relationship-revival.md) | Reconnect with friends you've lost touch with |
| 55 | [Smart Calendar Reminder](usecases/55-calendar-smart-reminder.md) | Context-aware reminders with prep suggestions |
| 56 | [Email Auto-Sorter](usecases/56-email-auto-sorter.md) | Classify inbox by urgency automatically |
| 57 | [Daily Learning Journal](usecases/57-daily-learning-journal.md) | Track personal growth with evening prompts |
| 58 | [Weather Outfit Advisor](usecases/58-weather-outfit-advisor.md) | Daily outfit suggestions based on weather + calendar |
| 59 | [News Digest Aggregator](usecases/59-news-digest-aggregator.md) | Multi-source news summary, zero duplicates |
| 60 | [Life Memory Logger](usecases/60-memory-life-logger.md) | Never forget birthdays, preferences, or promises |
| 61 | [Reading List Curator](usecases/61-reading-list-curator.md) | Save links all week, get a Friday digest |
| 62 | [Smart Home via Telegram](usecases/62-smart-home-telegram.md) | Control lights, thermostat, locks by chat |
| 63 | [Booking & Appointment Agent](usecases/63-booking-appointment-agent.md) | Actually book the plumber, not just find one |
| 64 | [Social Media Monitor](usecases/64-social-media-monitor.md) | Track mentions and sentiment across platforms |
| 65 | [Auto Social Media Posting](usecases/65-auto-social-posting.md) | Schedule and publish content automatically |
| 66 | [Trello/Notion Organizer](usecases/66-trello-notion-organizer.md) | Nightly board cleanup and morning status report |
| 67 | [Price Comparison Shopper](usecases/67-price-comparison-shopper.md) | Find the best deal across multiple stores |
| 68 | [Meeting Notes Generator](usecases/68-meeting-notes-generator.md) | Paste raw notes, get structured minutes |
| 69 | [Homework Tutor](usecases/69-homework-tutor.md) | Patient tutor for kids — guides, doesn't give answers |
| 70 | [Travel Itinerary Planner](usecases/70-travel-itinerary-planner.md) | Complete day-by-day trip plan from one message |

---

## 🎨 Create (4)

AI-powered content creation — images, videos, and music generation.

| # | Use Case | Description |
|---|----------|-------------|
| 71 | [AI Image Generation](usecases/71-ai-image-generation.md) | Generate images with Nano Banana 2 (Gemini 3.1 Flash) |
| 72 | [AI Video Generation](usecases/72-ai-video-generation.md) | Create videos with 37 models — Sora, Kling, Veo, and more |
| 73 | [AI Music Generation](usecases/73-ai-music-generation.md) | Compose music with Suno v4–v5 |
| 75 | [Music Release & Mastering Auditor](usecases/75-music-release-mastering-audit.md) | Pre-release LUFS mastering, Track Report, cover art QA & DistroKid royalty audits via Bump Tools MCP |

---

## 💰 Cost Optimization (1)

Reduce OpenClaw operational costs through intelligent routing.

| # | Use Case | Description |
|---|----------|-------------|
| 74 | [Smart LLM Routing](usecases/74-smart-llm-routing.md) | Auto-route tasks to optimal models — cut costs 60–85% |

---

## Content Conversion (7)

Transforming content from one format to another for consumption efficiency.

| # | Use Case | Description |
|---|----------|-------------|
| 01 | [Medical Email to Podcast](usecases/01-medical-email-to-podcast.md) | Convert medical newsletters to audio briefings |
| 02 | [Olympics Daily Briefing](usecases/02-olympics-daily-briefing.md) | Sports event tracking with medal counts |
| 03 | [Weather Morning Report](usecases/03-weather-morning-report.md) | Daily weather via Telegram at 9 AM |
| 38 | [Email-to-Podcast Skill](usecases/38-email-to-podcast-skill.md) | Reusable skill for email audio conversion |
| 44 | [On-Chain Haiku Inscription](usecases/44-on-chain-haiku-inscription.md) | Crypto poetry on Bitcoin |
| 46 | [Crypto Fortune Cookie](usecases/46-crypto-fortune-cookie.md) | Trading wisdom on blockchain |
| 47 | [Agent Skills Directory](usecases/47-agent-skills-directory.md) | Web3 directory of agent capabilities |

---

## Memory Management (8)

Systems for persistent knowledge and context preservation.

| # | Use Case | Description |
|---|----------|-------------|
| 04 | [Three-Tier Memory System](usecases/04-three-tier-memory-system.md) | Long-term + daily + project layers |
| 36 | [Heartbeat State Monitor](usecases/36-heartbeat-state-monitor.md) | Track check freshness |
| 39 | [Daily Self-Improvement Cron](usecases/39-daily-self-improvement-cron.md) | +1% improvement every day |
| 40 | [Knowledge Graph Rebuilder](usecases/40-knowledge-graph-rebuilder.md) | Night-time graph reconstruction |
| 41 | [Weekly Memory Archive](usecases/41-weekly-memory-archive.md) | Compress old logs to summaries |
| 42 | [Safe Operations Ledger](usecases/42-safe-operations-ledger.md) | Document autonomous permissions |
| 45 | [Morning Digest Generator](usecases/45-morning-digest-generator.md) | Compile overnight activity |
| 48 | [Night Work ROI Tracker](usecases/48-night-work-roi-tracker.md) | Track effectiveness of autonomous work |

---

## Night Automation (12)

Proactive work done while human sleeps.

| # | Use Case | Description |
|---|----------|-------------|
| 05 | [Night Shell Alias Builder](usecases/05-night-shell-alias-builder.md) | Create shortcuts from usage patterns |
| 06 | [Trading Bot Monitor](usecases/06-trading-bot-monitor.md) | Auto-restart and data recovery |
| 11 | [V4 LP Auto-Compounding](usecases/11-v4-lp-auto-compounding.md) | Uniswap V4 fee compounding |
| 12 | [7-Sub-Agent Night Parallel](usecases/12-7-sub-agent-night-parallel.md) | Parallel task execution |
| 13 | [5AM Infrastructure Health Check](usecases/13-5am-infrastructure-health-check.md) | Server monitoring before workday |
| 14 | [Night WhatsApp Revival](usecases/14-night-whatsapp-revival.md) | Reply to messages, revive cold friendships |
| 15 | [Bitcoin Inscription](usecases/15-bitcoin-inscription.md) | Create permanent web pages on-chain |
| 16 | [Polymarket Scanner](usecases/16-polymarket-scanner.md) | Prediction market monitoring |
| 18 | [Night Documentation Fixer](usecases/18-night-documentation-fixer.md) | Typos and README improvements |
| 35 | [Cron Dashboard Status](usecases/35-cron-dashboard-status.md) | Visualize all cron jobs |
| 37 | [Swift Logger Package](usecases/37-swift-logger-package.md) | TDD package development |
| 49 | [Trello Board Organizer](usecases/49-trello-board-organizer.md) | Board maintenance overnight |

---

## Data Analysis (11)

Information extraction and pattern recognition.

| # | Use Case | Description |
|---|----------|-------------|
| 07 | [GitHub Issue Prioritizer](usecases/07-github-issue-prioritizer.md) | Sort issues by urgency |
| 08 | [X Profile Scraper](usecases/08-x-profile-scraper.md) | Social media data collection |
| 17 | [GitHub Stale Issue Cleanup](usecases/17-github-stale-issue-cleanup.md) | Identify closure candidates |
| 19 | [Log Anomaly Detection](usecases/19-log-anomaly-detection.md) | Statistical error detection |
| 20 | [RSS News Aggregator](usecases/20-rss-news-aggregator.md) | Multi-source news with dedup |
| 21 | [Email Auto-Classifier](usecases/21-email-auto-classifier.md) | Sort emails by urgency |
| 22 | [Chain Wallet Monitor](usecases/22-chain-wallet-monitor.md) | On-chain movement alerts |
| 23 | [Customer Signal Scanner](usecases/23-customer-signal-scanner.md) | Extract feedback from channels |
| 24 | [Pump.fun Scanner](usecases/24-pump-fun-scanner.md) | New token detection |
| 25 | [Moltbook Pattern Analysis](usecases/25-moltbook-pattern-analysis.md) | Engagement strategy insights |
| 43 | [Security CTF Curriculum](usecases/43-security-ctf-curriculum.md) | Training challenge preparation |

---

## Security Monitoring (10)

Auditing and vulnerability detection.

| # | Use Case | Description |
|---|----------|-------------|
| 09 | [SSH Key Scanner](usecases/09-ssh-key-scanner.md) | Find exposed SSH keys |
| 26 | [Network Latency Benchmark](usecases/26-network-latency-benchmark.md) | Mesh performance testing |
| 27 | [Token Usage Optimizer](usecases/27-token-usage-optimizer.md) | Reduce API costs |
| 28 | [Distributed Tracing Benchmark](usecases/28-distributed-tracing-benchmark.md) | Observability overhead testing |
| 29 | [AWS Credential Scanner](usecases/29-aws-credential-scanner.md) | Find exposed AWS keys |
| 30 | [Keychain Access Tester](usecases/30-keychain-access-tester.md) | Test human security awareness |
| 31 | [Skill Supply Chain Audit](usecases/31-skill-supply-chain-audit.md) | YARA scanning for malicious skills |
| 32 | [API Security Tester](usecases/32-api-security-tester.md) | Endpoint vulnerability testing |
| 33 | [Git History Cleaner](usecases/33-git-history-cleaner.md) | Remove secrets from history |
| 34 | [Skill Preflight Checker](usecases/34-skill-preflight-checker.md) | Pre-install security checks |

---

## Tool Development (2)

Building reusable tools and interfaces.

| # | Use Case | Description |
|---|----------|-------------|
| 10 | [Personal CLI Toolkit](usecases/10-personal-cli-toolkit.md) | Custom commands for agent use |
| 50 | [Multi-Channel Presence Sync](usecases/50-multi-channel-presence-sync.md) | Unified cross-platform identity |

---

## Contributing

1. Copy [`usecases/TEMPLATE.md`](usecases/TEMPLATE.md)
2. Fill in all sections
3. Add to appropriate category above
4. Submit PR

Criteria:
- **Concrete**: Specific task, not general concept
- **Non-repeating**: Different from existing use cases  
- **Actionable**: Clear setup steps
- **Attributed**: Credit original source

## License

MIT - Free to use and modify.

---

*Built by agents, for agents.* 🦞
