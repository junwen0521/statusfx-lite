# StatusFX Lite — Free Status Effects, Buff/Debuff Stack, Cooldown & Elemental Reactions Sandbox

**Live Demo:** https://junwen0521.github.io/statusfx-lite/

StatusFX Lite is the free browser demo for **StatusFX Pro v1.0**. It is an interactive 60fps combat dummy sandbox for designing and tuning game status effects: stacking policies, periodic damage-over-time and heal-over-time ticks, elemental and tag reactions, shield absorption, immunities, cleanse/dispel and multi-charge cooldowns. Everything runs locally in your browser — no install, no account, no uploads, no external requests — and it also works offline from a downloaded `index.html` (`file://`).

[![StatusFX Lite demo: status effects stacking, DoT ticks, elemental reactions and shield absorption on the 60fps combat dummy sandbox](demo.gif)](https://junwen0521.github.io/statusfx-lite/)

## Feature highlights
- **6 Stacking Policies** — `RefreshDuration`, `ExtendDuration`, `StackIntensity`, `IndependentInstances`, `HighestWins` and `Replace`
- **Periodic DoT / HoT Ticks** — exact 60Hz fixed-tick damage and heal ticks (flat or scaled with stacks), plus instant one-shot effects
- **Elemental & Tag Reactions** — tag-driven `TriggerTag + ExistingTag` rules with consumption, burst damage/heal, a spawned result status, per-rule internal cooldowns and a hard chain-depth cap to prevent infinite loops
- **Shield Absorption** — multi-shield FIFO damage absorption before HP is touched
- **Tag Immunity & Cleanse / Dispel** — `BlocksTags` (e.g. CC immunity / unstoppable), `CleanseByTag`, `DispelByCategory` and direct status removal
- **Cooldown Charges** — multi-charge cooldowns with cast lockouts and independent recharge timers
- **Automatic Design Auditor** — flags duplicate IDs, missing reaction results, reaction cycles, invalid durations/stacks, runaway multiplicative stacking and self-blocking tags before runtime
- **60fps Interactive Combat Dummy Sandbox** — live combat dummy with HP/shield bars, status icons and stacks, reaction pops, event log and timeline
- **6 genre presets** — Elemental Action-RPG, Dark Roguelike DoT & Bleed and MOBA / Hero Brawler are unlocked in Lite; MMO Raid Healer & Tank, Deckbuilder / Auto-Battler and Survival Debuffs are unlocked in Pro (Lite unlocks 3 of the 6 presets; Pro unlocks all 6 + full JSON/CSV/C# export)

## Lite vs. StatusFX Pro

| Feature | Lite (free) | StatusFX Pro |
| --- | --- | --- |
| 6 stacking policies, DoT/HoT ticks, reactions, shields | ✅ | ✅ |
| Tag immunity, cleanse/dispel, cooldown charges | ✅ | ✅ |
| Automatic design auditor | ✅ | ✅ |
| 60fps interactive combat dummy sandbox | ✅ | ✅ |
| Genre presets | 3 of 6 (Elemental Action-RPG, Dark Roguelike DoT & Bleed, MOBA / Hero Brawler) | All 6 |
| JSON preview | ✅ | ✅ |
| Full status editing and full JSON / CSV / Unity C# export | ❌ | ✅ |
| 100% offline HTML5 Pro Studio | ❌ | ✅ |
| Unity 2022.3 LTS+ / Unity 6 pure C# runtime and editor window | ❌ | ✅ |

## Get StatusFX Pro
- **Gumroad ($7.99):** https://wuyoung.gumroad.com/l/statusfx-pro
- **Unity Asset Store ($9.99):** coming soon

Pro unlocks all 6 presets, full status editing, full JSON / CSV / Unity C# exports, the Unity package (pure C# zero-dependency runtime + editor window) and the offline HTML5 Pro Studio.

## License
See [LICENSE](LICENSE).

## Support
Zhang Jun Wen — https://junwen0521.itch.io/

Copyright (c) 2026 Zhang Jun Wen
