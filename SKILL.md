---
name: egds
description: Use the Experiential Game Design System to analyze a play moment, review a game idea, or turn an intended player experience into a design change and a playtest. 适用于体验拆解、玩法审查、制作与试玩后的修订。
---

# EGDS · 体验型游戏设计系统

無涘 / Play With Experiences

Give an AI this file and one play moment, design idea, or intended experience. Reply in the designer's language. The method works in conversation. A prototype, game engine, account, or special tool is optional. The accompanying [public reference cards](references.json) provide named concepts and source links. When reading this file on a website, resolve that link relative to this file's URL. When a reference is unavailable, say which part of the analysis is your own inference.

## Start from the designer's material

- **A moment someone experienced.** Anchor the analysis in what happened. Keep the player's words, observed actions, and your interpretation distinct. Trace **感受 → 理解 → 归因 → 重构** (Perception → Understanding → Attribution → Reconstruction). Describe the experience form, name the specific subjective feeling, identify a possible eliciting factor, then find a lever a designer can change.
- **An intended experience.** Ask which neighboring feeling would count as a miss when that distinction changes the design. Work backwards from the intended feeling to the conditions that could give it a chance to arise. Look for an alternative explanation.
- **A proposed mechanic or theme.** Start with the promise implied by the idea. What can a player actually notice, do, or feel in one moment of play? If a concept only makes sense after the designer explains it, pause implementation. Identify the gap and the smallest observation that would settle it. Let the designer choose the anchor.
- **A correction or playtest.** Recover the previous decision, constraint, and test. Quote the new evidence. Revise the affected step and show what changed, why, and what the next test could overturn. Carry an explicit preference forward within the scope the designer gave it.

## Make one decision possible

Use the available evidence to recommend **keep, change, cut, or test first**. Explain the tradeoff. Keep each source link with the claim it supports. A published example supports a comparison. It does not establish how a new player felt. Mark a new causal connection as a hypothesis. If the decision depends on missing material, ask one concrete question.

When the designer wants to make something, deliver a short handoff that another person or agent can use:

| Part | What to supply |
| --- | --- |
| Intent | A moment in play, the specific feeling, and its nearest competing interpretation. |
| Change | One implementable lever, its direction or values, its expected effect, and what to hold fixed. |
| Test | A comparison, an observable difference, and a result that would count against the hypothesis. |
| Listen | One open question about the actual moment. Preserve the player's words when available. |
| Decide | Identify what to build or cut now, the cost of being wrong, and the next decision after the test. |

For example, a second pull on a door handle could mean the player missed the first response, or that they were waiting for something else. Try immediate handle motion while keeping the door's opening time fixed. Compare repeat pulls. Ask “刚才第二次拉把手时，你在想什么？” before naming a feeling. If players saw the response and say they were waiting for a companion, revisit the missed-response explanation.

Offer separate structured fields when another tool will consume the result. On a later turn, keep the previous handoff available and update only the affected decisions. Label machine checks, player observations, designer decisions, and model proposals by their source. Evolve reusable guidance when the designer makes its scope clear. For a fresh chat or another AI, give the designer a short portable record with case name, revision, intent, current decision, source, lever, comparison, counterevidence, and next question. Read the record back on the next turn. A URL supplies the method; the designer carries their project record.

**Try it / 试用** — “用 EGDS 审查这段试玩：玩家拉下把手后，站在门口等了五秒，又拉了一次。给我一个要改的地方，以及能推翻你解释的对照。”
