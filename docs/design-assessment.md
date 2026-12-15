# Scouter: Design Assessment and Future Direction

**Status:** Advisory discussion document; not an approved implementation plan  
**Date:** December 14, 2026  
**Reviewed baseline:** v0.7.0, commit [5346c332779861e5bcc8de6174a65c14b2c570c4](https://github.com/Krazy-Killa/Scouter/commit/5346c332779861e5bcc8de6174a65c14b2c570c4)

This assessment captures design recommendations following a review of the README, feature guide, roadmap, changelog, package manifest, release workflow, and selected source implementation. It supplements rather than replaces [the existing roadmap](roadmap.md). Proposed mechanics, release numbers, and interface designs are illustrative and require maintainer approval. Tests were not executed, live player statistics were not examined, and the proposed interfaces have not been validated in Discord.

## 1. Project identity

Scouter's strength is that it is more than a conventional Discord leveling bot. Base power, racial transformations, stamina, training, God Ki and cooperative awakening already form a coherent RPG progression foundation. Consent-based sparring adds a social use for effective power.

The recommended direction is a **persistent, Dragon Ball-inspired social RPG that complements a Discord community without dominating it**. Casual participants should progress through normal community activity; engaged players can choose deeper training, mastery, combat and cooperative activities.

The key opportunity is to give players more interesting decisions and uses for their accumulated power. Avoid turning Discord into a full MMORPG client or making routine participation feel like a mandatory daily grind.

| Area | Qualitative assessment |
| --- | --- |
| Core concept and thematic identity | Strong |
| Progression and resource management | Strong foundation |
| Long-term retention | More intermediate goals needed |
| Racial differentiation | Underdeveloped |
| Combat | Early, deliberately lightweight foundation |
| Discord interaction | Good; opportunity for more discoverable controls |
| Architecture | Promising modularization |
| Reliability and security | Require independent verification |

## 2. Discord-first interaction design

Design for asynchronous play, short interactions and mobile screens.

| Platform constraint | Recommended response |
| --- | --- |
| API rate limits | Batch notices, avoid frequent message edits, respect retry information and use bounded queues. |
| Initial interaction acknowledgment deadline (three seconds) | Acknowledge or defer promptly before slower work. |
| Interaction tokens expire (15 minutes) | Store durable gameplay state separately; acknowledge fresh button interactions with their own tokens. Never rely on an old token for a persistent encounter. |
| Message layout and component limits | Use short, paginated panels instead of sprawling embeds or dense controls. |
| Ephemeral visibility | Use private personal management; shared multiplayer encounters need explicit consent and participant-specific authorization. |
| Disabled DMs | Do not require DMs to participate. Provide an in-server flow. |
| Privileged Message Content Intent | Verify current access requirements and policies before scaling; plan a graceful degraded experience if message content is unavailable. |
| Deleted messages, missing permissions and restarts | Keep server-side state authoritative and allow safe recovery, expiry or cancellation. |
| Mobile interaction | Minimize command arguments, use accessible labels and avoid conveying state through color alone. |

### Character management panel

Introduce an optional `/scouter` entry point while preserving existing slash commands. The private panel could offer Profile, Forms, Training, Abilities and Achievements navigation, with clear unlock requirements, power readings, resource costs and cooldown information.

Illustrative layout (not a real Discord screenshot or approved character state):

```text
SCOUTER / WARRIOR IDENTIFIED
Race: Saiyan | Tier: 28
Base power: ...
Effective power: ...
Active form: Super Saiyan 2
Stamina: 7,250 / 10,000
Next tier: ...
[Profile] [Forms] [Training]
[Abilities] [Achievements]
```

Explore Discord Components V2 for text displays, containers, separators and richer layouts. Verify actual component budgets, flags and compatibility with the locked discord.js version before adopting it. Components V2 changes the message format and is not simply an extension of ordinary embeds. Existing embeds with buttons and select menus are a viable incremental alternative.

Replace reaction-based leaderboard pagination with buttons, which would remove the need for Manage Messages permission specifically for removing pagination reactions. Retain requester authorization, expiration behavior and appropriate error handling. Component actions must revalidate guild, user, current state, privacy and permissions on the server; a visible button is not authorization.

## 3. Progression and transformation mastery

The documented estimate of roughly nine months to reach overall Tier 64 for an active player gives major transformations meaningful weight. The concern is not necessarily the duration, but the gaps between meaningful accomplishments. For Saiyans, the Tier 33 to Tier 50 transformation gap is particularly notable; other races have fewer racial forms.

Consider mastery as an intermediate progression layer instead of adding numerous transformations or accelerating leveling indiscriminately.

| Illustrative mastery stage | Purpose |
| --- | --- |
| I: Newly Awakened | Form unlocked |
| II: Controlled | Improved stamina efficiency |
| III: Refined | Further proficiency and resource control |
| IV: Mastered | Full proficiency and cosmetic recognition |

Mastery could grow from eligible training, appropriate form usage and challenges. It should primarily improve efficiency and control, with bounded benefits, rather than introducing another enormous power multiplier. Do not reward message spam or repeated low-effort actions. Older forms should remain useful after newer ones unlock.

Unlock progression, mastery progression and effective combat power should remain distinguishable. Additional achievements and optional daily or weekly objectives can fill gaps with cosmetic or carefully capped rewards; avoid mandatory streak pressure and unrestricted reward stacking.

## 4. Meaningful racial identities

Race selection should affect play style, not just available multipliers. Proposed identities:

| Race | Identity | Possible mechanics |
| --- | --- | --- |
| Saiyan | Adaptation and explosive growth | Transformation variety, conditional comebacks, training proficiency; unstable forms impose strain. |
| Human | Discipline and technique | Resource efficiency, technique mastery and sustained performance. |
| Namekian | Endurance and regeneration | Recovery, defensive abilities, meditation and cooperative support. |
| Frieza Race | Raw power and suppression | Burst potential, controlled suppression and demanding resource management. |

These are concepts, not implemented perks. No race should become the obvious universal choice. Establish balance across the four existing races before expanding to Majins, Androids or additional races. Preserve existing characters, race-lock decisions and universal God Ki through upgrades.

## 5. Give Ki a distinct purpose

Do not introduce a second long-term meter that duplicates stamina.

| Resource | Intended role |
| --- | --- |
| Base power | Permanent accumulated progression |
| Effective power | Current transformed strength |
| Stamina | Training, physical endurance and transformation upkeep |
| Ki (proposed) | Techniques, energy attacks and defensive abilities |
| Health (proposed) | Temporary encounter condition, if tactical combat requires it |

Initially, Ki and health could be local to a combat encounter, restored between encounters. This isolates the experiment from permanent progression and avoids daily resource-management burdens. Friendly sparring should not remove permanent base power.

## 6. Optional tactical sparring

Preserve the current automatic three-round consent-based bout as Quick Spar. Add tactical play only as an optional experiment.

| Mode | Purpose |
| --- | --- |
| Quick Spar | Existing automated power-weighted combat |
| Tactical Spar | Short, full-power encounters with techniques and resource management |
| Equalized Spar | Normalized combat strength emphasizing choices and technique |

Start with approximately three to five rounds, and a few understandable actions: Strike, Guard, Ki Blast and Charge Ki. Both players commit their choices privately; resolve the round after both have committed, so the second participant cannot react to the first choice. Update a shared battle message rather than sending a new message for each action.

Define challenge consent, action deadlines, inactivity, forfeits, cancellation, concurrent encounters, privacy changes, stale buttons, deleted messages, crash recovery and idempotent resolution before implementation. Decide explicitly whether and when forms can change during an encounter.

Lore-based power disparities must not make tactical decisions irrelevant. Equalized Spar gives newer players a competitive option without months of prerequisite progression. Any combat power normalization should be separate from canonical displayed power. Cosmetic win/loss records, optional spar achievements and a per-pair cooldown can be evaluated after basic encounter integrity is established. Avoid farmable progression rewards.

## 7. Cooperative world events and squads

Shared asynchronous goals may offer the strongest opportunity for long-term community engagement. A server event such as The Battle for Earth could run for one or more days, with members choosing Attack, Defend or Support contributions. One shared message would report aggregate enemy strength, time remaining and participation. Lower-power characters should have useful contributions, not simply watch higher-power players complete the event.

Other possible themes include tournaments, android crises, Dragon Ball searches, galactic invasions and divine trials. These are creative examples, not scheduled events.

Start with owner-enabled events in a designated channel, limited contribution frequency, clearly defined event lifecycles and capped rewards. Avoid obligatory notifications, excessive message updates or requiring everyone to be online simultaneously. Introduce squads and combined rankings only after individual and event state are robust. Assess intellectual-property implications before public distribution of franchise-specific assets or monetized content.

## 8. Evidence-based progression balancing

Current documented training values show a coherent tradeoff between reward per session and stamina efficiency:

| Form | Base power per training session | Stamina cost | Power per stamina |
| --- | ---: | ---: | ---: |
| Normal / Beyond God | 5,000 | 10 | 500 |
| Super Saiyan | 244,000 | 500 | 488 |
| Super Saiyan 2 | 480,000 | 1,000 | 480 |
| Giant Namekian / Final Form | 570,000 | 1,200 | 475 |
| Super Saiyan 3 | 1,880,000 | 4,000 | 470 |
| Potential Unleashed | 1,150,000 | 2,500 | 460 |
| Super Saiyan God | 2,025,000 | 4,500 | 450 |
| Golden Form | 2,700,000 | 6,000 | 450 |
| Super Saiyan God Super Saiyan | 2,125,000 | 5,000 | 425 |

These ratios use documented unstacked costs and rewards, not observed player behavior. With 24-hour training cooldowns and 2,000 stamina recovered per day in base form, a transform-train-revert-recover routine may dominate. Validate this before changing established values.

Develop an offline, deterministic progression simulator covering at least a year of simulated play. Include casual, regular and highly active participants; message eligibility and reward variability; starting state; cooldown timing; form unlocks; stamina recovery and consumption; training decisions; God Ki awakening and pity rules; and racial differences. Compare time to milestones, reward sources, resource efficiency, strategy diversity and disparities. Use anonymized aggregate feedback where appropriate, not raw Discord conversations. Avoid treating a simple steady-state reward estimate as a complete simulation.

## 9. Server configuration, privacy and leaderboards

Consider an owner-controlled settings interface for allowed progression channels, announcement channels, sparring availability, world events and notification preferences. Any future delegated administration requires an explicit permission model; do not silently widen existing owner-only controls.

Separate full tracking opt-out from profile visibility, leaderboard visibility and sparring invitations. Existing opt-out must continue to remove active progression data and prevent unauthorized access or mutation. Define deletion, pending challenge cleanup and backup restoration behavior for every new data type.

Consider separate leaderboard categories:

- Base power: stable accumulated progression.
- Current power: existing transformation-dependent strength.
- Training and mastery: accomplishments and proficiency.
- Seasonal and squad rankings: recent or cooperative activity, if introduced.

Do not reset permanent progression to implement seasons. Ensure every category respects applicable privacy settings and guild isolation.

## 10. Engineering priorities

Conduct an independent, read-only source audit before significant gameplay expansion. The following are audit targets, not confirmed vulnerabilities:

| Area | Verification target |
| --- | --- |
| Concurrency and idempotency | Simultaneous messages, training, transformations and repeated interactions |
| Numeric precision | Safe integer boundaries, extreme power multiplication, rounding and formatting |
| Persistence and migration | Atomic state updates, crash recovery, schema compatibility and rollback |
| Sparring lifecycle | Duplicate acceptance, stale buttons, timeout and restart recovery |
| Privacy | Data deletion, pending challenges, logs, backup restoration and opt-out preservation |
| Authorization | Guild isolation, participant identity and owner checks |
| Discord lifecycle | Reconnects, missing permissions, rate limits and expired interactions |
| Dependencies and release integrity | Supported versions, advisories, locked installs, clean packaging and migration tests |
| Gameplay invariants | Race locks, valid transformations, resource bounds and cooldown enforcement |

JavaScript integers are exact only up to Number.MAX_SAFE_INTEGER (9,007,199,254,740,991). Define an explicit numeric policy for permanent and effective power, including overflow, serialization and comparison. Do not switch to BigInt or another representation without reviewing compatibility and migration consequences.

A preliminary documentation/implementation discrepancy warrants investigation: the README describes a race lock at 1,000,000 base power, while selected logic in progression.js compares earned power (points minus the starting 2,500) against the threshold. Determine whether displayed base power or earned power is authoritative; verify all relevant paths before changing either. This is an observation, not a confirmed defect.

### Incremental architecture

```text
Discord interface (commands, components, events)
    -> Application services (authorization, sessions, orchestration)
        -> Progression / Transformation / Combat / Event rules
            -> Persistence (SQLite, versioned records, migrations)
```

Keep gameplay rules testable without a Discord connection. Extract service boundaries incrementally; avoid a speculative rewrite. SQLite, JavaScript and the current deployment model can remain unless demonstrated requirements justify a change. Maintain existing release packaging and add focused verification where needed. An external web server, microservices and TypeScript migration are not immediate prerequisites.

## 11. Candidate phased roadmap

The following sequence and version labels are proposals only. Existing roadmap items and release decisions remain under maintainer control.

| Candidate phase | Focus | Suggested exit condition |
| --- | --- | --- |
| v0.7.x: Foundation and Reliability | Independent audit, corrections, migration verification, progression simulator | Material findings resolved or explicitly accepted; existing data and behavior protected. |
| v0.8: Scouter Interface | Character panel, button pagination, configuration and privacy | Mobile and desktop usability, permission and lifecycle checks pass. |
| v0.9: Path of the Warrior | Mastery, racial differentiation, intermediate achievements | Simulated balance and migration compatibility established. |
| v0.10: Power Unleashed | Encounter Ki, optional tactical and equalized sparring | Consent, combat integrity, restart and abuse-resistance checks pass. |
| v0.11: United Warriors | Squads, cooperative objectives and events | Bounded rewards, asynchronous participation and operational limits validated. |
| v1.0: A World of Warriors | Stable, balanced and documented social RPG | Maintainer-approved release criteria and operational readiness met. |

Prioritize an independent audit, then the interactive interface and mastery. Keep phases separately authorized, with reversible migration plans and focused tests. Gather community feedback before committing to balance or combat changes.

## 12. Scope guardrails

Avoid real-time combat, massive inventories, speculative economies, hundreds of collectibles, mandatory daily tasks, uncapped power inflation and AI-generated narration for every encounter. An optional Discord Activity or external dashboard may eventually help advanced interactions, but should not be a prerequisite for ordinary gameplay. Review applicable franchise rights before using official art, audio, logos or monetizing franchise-specific material.

## Conclusion

Scouter can distinguish itself as a social RPG where conversation contributes to a character's journey, transformations represent achievements, and every warrior has a role to play. The game should be there when members choose to engage with it, not demand constant attention.

The recommended next step is a scoped independent audit followed by an evidence-based design and implementation plan. No feature, balance change or release is authorized by this assessment alone.

## References

- [README and current mechanics](../README.md)
- [Feature guide](features.md)
- [Existing roadmap](roadmap.md)
- [Changelog](../CHANGELOG.md)
- [Core progression implementation](../progression.js)
- [Discord developer documentation](https://discord.com/developers/docs/intro)
- [Discord interaction responses](https://discord.com/developers/docs/interactions/receiving-and-responding)
- [Discord components](https://discord.com/developers/docs/components/overview)
- [Discord rate limits](https://discord.com/developers/docs/topics/rate-limits)
- [Discord privileged intent access changes](https://support-dev.discord.com/hc/en-us/articles/40281523410967-Changes-to-Privileged-Intent-Access-for-Discord-Apps)
- [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)

Recheck current Discord API limits, policy requirements and library compatibility when implementation begins.
