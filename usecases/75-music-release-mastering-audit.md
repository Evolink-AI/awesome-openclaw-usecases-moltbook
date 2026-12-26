# Music Release & Mastering Auditor

## Introduction

Independent musicians waste hours before every release checking loudness targets, inspecting WAV masters for inter-sample clipping or upsampled Fake-FLAC transcodes, verifying 3000x3000 distributor artwork compliance, and reconciling DistroKid/TuneCore royalty CSVs by hand.

By connecting OpenClaw to the free **Bump Tools** remote Streamable HTTP MCP server (`https://tools.bump.fm/api/mcp`, 36 deterministic audio DSP & music-business tools), an agent automates full pre-release QA, mastering normalization, split sheets, and monthly royalty audits in one workflow — e.g., checking a finished single WAV against Spotify `-14 LUFS` / `-1.0 dBTP` rules and auditing a DistroKid TSV statement for `$0` payout anomalies before drop day.

## Skills You Need

| Skill | Source | Purpose |
|-------|--------|---------|
| `bump-tools-mcp` | [GitHub (MIT)](https://github.com/BumpIntoPresent/bump-tools-mcp) / [SKILL.md](https://tools.bump.fm/SKILL.md) | Connects all 36 remote Bump Tools MCP utilities (Track Report, LUFS meter, Quick Master, Cover Art Studio, RoyaltyLedger, Release Planner) |

## How to Setup

### 1. Configuration

Install the 8 modular Bump Tools Agent Skills:

```bash
npx skills add BumpIntoPresent/bump-tools-mcp
```

Add the remote Streamable HTTP MCP endpoint to your OpenClaw MCP configuration (free Bump.fm Artist Account via OAuth 2.1 or Bearer token at `https://tools.bump.fm/mcp`):

```json
{
  "mcpServers": {
    "bump-tools": {
      "type": "http",
      "url": "https://tools.bump.fm/api/mcp"
    }
  }
}
```

### 2. Prompt Template

Add to your `SKILL.md`:

```markdown
## Music Release & Mastering Auditor

Before every music release or royalty cycle:
1. Run `bump_track_report` on the master WAV and report integrated LUFS, true peak (dBTP), stereo phase correlation, Fake-FLAC spectral cutoff, BPM, key, and top 15s hook timestamps.
2. Validate cover artwork with `bump_cover_art_studio` against TuneCore/CD Baby/Spotify rules.
3. Audit distributor royalty CSV/TSV exports with `bump_royalty_ledger` to flag $0 payouts, YouTube Red gaps, and collaborator splits.
4. Generate a release milestone `.ics` schedule via `bump_release_planner`.
```

## Success Metrics

- [ ] Master WAV verified with exact EBU R128 LUFS, true peak <= -1.0 dBTP, and zero Fake-FLAC cutoff warnings
- [ ] Cover art passes 3000x3000 RGB & store text/safe-zone validation before distributor upload
- [ ] Royalty statement reconciled with all `$0` payout rows and collaborator splits accounted for
- [ ] Release rollout `.ics` calendar generated with editorial pitch deadlines

---

*Credit: Bump.fm (`BumpIntoPresent`) — [tools.bump.fm](https://tools.bump.fm) / [bump-tools-mcp](https://github.com/BumpIntoPresent/bump-tools-mcp)*
