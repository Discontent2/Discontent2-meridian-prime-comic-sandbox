# SOLVENCY: The Double Ledger — a Lodestar upper-tier casino and salon game

> **Current playtest edition:** [SOLVENCY v2.0-RC1: The Corporate Edition](solvency-double-ledger-v2.0-rc1.md) · [Official PDF](solvency-double-ledger-v2.0-rc1.pdf). The H039 rules below remain preserved as the historical v1.0-RC1 record; use v2.0-RC1 for new Corporate Edition playtests.


**Canon Weight:** Upper-Tier Institutional Custom (provisional classification; no numeric tier assigned)  
**Sandbox Status:** H039 / v1.0-RC1 / G010-C computational certification complete; human pilot pending  
**Canon Status:** Sandbox candidate; not promoted to main canon  
**Primary Location:** The Lodestar  
**Cultural Affiliation:** World Works Corporation / upper tiers  
**Protected Mystery Contact:** None  
**Route / Jurisdiction Impact:** None  
**Story Use:** Favored gambling card game of upper-tier casinos and private salons aboard The Lodestar.  
**Recommended Review Path:** Freeze H039; blind physical playtest; optional canon review.

## At the table

SOLVENCY revolves around concealed holdings, public exposure, hostile acquisitions and the withdrawal and reinvestment of assets. The four-player Salon and six-player Grand Table are the preferred forms; two- and three-player private tables are secondary. The fictional stakes are part of the setting; real-world development uses play chips only.

> An asset withdrawn is not an asset lost.

## Official prototype rules — v1.0-RC1

Use the classic 108-card UNO deck (76 numbers, 24 colored actions, 4 Wilds, 4 Wild Draw Fours), with no additional cards. Players 2–6; five-player play remains untested. Each player antes one play chip if wagering. Seat by seat deal two numerical cards face down in the ledger and five ordinary operational cards to the private hand. Numerical draws take the first number from the top without altering skipped actions' relative order. Reveal a numerical matching marker. Start clockwise; rotate the opening seat in later rounds.

The ledger holds two permanent concealed numbers plus up to three exposed numbers. On an active turn either invest a matching number, play an action, draw one ordinary card (ending the turn), or stand. Match current color or last number/action symbol; Wild and Wild Draw Four are always legal and choose any color. Track the last played symbol and chosen color independently of the physical card. Attacks, reclamation and draws do not change that state. No UNO declaration, stacking or challenge restriction. Total above 21 is immediate insolvency; five occupied solvent slots automatically stand. Exactly 21 alone does not automatically stand. Standing protects from attacks, ends card turns, but permits commitment-stage participation.

Skip bypasses the next active player. Reverse reverses direction and skips on an original two-seat table. Bypass stood, folded and insolvent players. A sole active player may keep taking turns if another solvent player is stood; never attack yourself.

Draw Two offers two numbers to the next active opponent, who chooses one; Wild Draw Four offers four, of which the defender chooses three. Reduce required retained count to the lesser of available ledger spaces, offered numbers and normal count. Discard unused numbers. With no target or no numerical offer the attack has no numerical effect. Attacks do not skip the defender's normal turn.

**Reclamation Clause:** Instead of accepting a nonempty offer, the defender may return one already-exposed numerical asset to the operational hand, discard the entire offer, and remain in play. Zero is eligible; the concealed pair cannot be reclaimed. No limit or turn penalty. Reinvest only on a legal later turn.

Maintain the physical marker (initial numerical card or action card) separately from a number committed to a ledger. Discard the previous physical marker when replaced. Recycle eligible discards into the remaining draw pile and shuffle if no ordinary card or required number remains; keep current physical marker and all player-held cards out of recycling. A shortened attack uses available numbers; if a normal draw is impossible, stand. Restore all cards between rounds.

### Commitment and settlement

Fixed one-chip ante and up to two fixed one-chip wagering stages. First Commitment after two actual card turns per original seat, if active play continues; Final Commitment after card play closes and before revealing. A stage is omitted if fewer than two solvent players remain. Clockwise order from first seat at stage one, next original seat at stage two. Check or open one chip; if opened, every other eligible player calls or folds, including earlier checkers. No raises or side pots. The opener cannot withdraw. Stand does not prevent a later fold. Three chips available at start is a tabletop eligibility convention.

Card play closes when no active player remains, only one solvent participant remains, or 60 actual card turns elapse. Final Commitment follows where eligible. Lone survivor collects pot; otherwise reveal surviving ledgers and compare highest solvent total, then combination, then category-specific comparison. Exact ties split; fractional points are preferred for exact replication. For indivisible chips, divide evenly and award remainders clockwise among tied winners from opener (tabletop convention). Refund if no eligible winner. Non-wagering mode awards one point per win, shared on ties.

### Combination hierarchy

Descending: Quintet (five of a kind), straight flush, four of a kind, full house, flush, straight, three of a kind, two pair, one pair, high card. Straights and flushes require three or more cards; no wraparound, no wild substitution. Numerical total always takes precedence, even over a Quintet. Within category, sort equal-value groups by descending multiplicity, then descending number, and compare the resulting group-value tuple lexicographically (longer wins if identical prefix). A straight or straight flush uses its highest number instead. Color alone never resolves a tie.

## Advanced plays

- **The Empty Asset / Zero Shield:** Concealed 9+9 and exposed zero total 18; a Draw Two offer of 4 and 6 is fatal. Reclaim zero to remain at 18 and potentially reinvest later.
- **Strategic Retreat:** A ledger at 19 can reclaim an exposed 3 to survive a fatal offer, retreat to 16, and rebuild through matching.
- **Accidental Gift:** Four cards totaling 14 receive Wild Draw Four offering 1, 2, 3, 7. Only one slot is open, so the defender may choose 7 and automatically stand at 21.
- **Double-Ledger Ambiguity:** Public 4+4+3 could hide 4+6 for 21 with three of a kind. Public exposure is not total exposure.
- **Closing Decision:** At 20 with four cards, stand or remain vulnerable in pursuit of 21. Zero may improve a combination or complete a ledger without increasing exposure.

Examples are illustrative legal positions, not replay receipts.

## Frozen certification record

G001–G010-C developed the blackjack/UNO/poker synthesis, Double Ledger (H004), liquidation (H029), and asset reclamation (H039). G010-C corrected card recycling and final wagering; reported 7,680 primary rounds, 960 extended audit replays, 92,841 engine invariant checks and no reported failures. Cumulative project-reported simulations: 287,649, including comparisons and replays, not independent games. Human enjoyment, five-seat compatibility, the practical closing procedure and optimal strategy remain unverified.

Release deliverables prepared in the originating ChatGPT project (downloadable there; binary files not uploaded to this repository):
- SOLVENCY_Double_Ledger_v1.0-RC1_Rules_and_Advanced_Plays.pdf
- SOLVENCY_H039_v1.0-RC1_Frozen_Certification.zip
- Original engine: solvency_g010c.py — SHA-256 `e8e3670ea5d1b7025bcdcdeea24c3c3f3c4ec403b1fb6b934c7686ced9bed7be`.
- Original results: solvency_g010c_results.json — SHA-256 `a0a96b31968e8eb89f207f72a0f49de19341a82372889b7191e1bfc552c0c7d1`.
- Original audit: solvency_g010c_audit.py — SHA-256 `1211b4301b0d27f0886296243ea2c6f04657427a87f83c4e9073daea1ff90cef`.
- Original audit results: solvency_g010c_audit_results.json — SHA-256 `d2195f42a56c08f731f92a9199637ff193e6a5578956434eb7f8c87c8646f132`.

The engine is a heuristic simulator, not a human game client. Its bytes are frozen without edits. Dealer rotation, three-chip eligibility, private insolvency verification, physical marker tracking, whole-chip remainder order and 60-turn closing are tabletop conventions rather than separately simulated mutations. No further broad mutation is recommended pending human playtesting.

## Related customs

- [Suture: Equilibrium](../craton/suture-equilibrium.md) — Craton / Geodeum bar game.
- [Undertow: Three Tides](../hydropolis/undertow-three-tides.md) — Hydropolis / Drowned Circuit.
- [Last Haul: Paperless Veteran](../prime-ops/last-haul-paperless-veteran.md) — Prime Ops / Traverse culture.

Search terms: SOLVENCY, Double Ledger, Lodestar casino game, World Works Corporation salon game, H039, G010-C, Reclamation Clause, Empty Asset, Zero Shield, Quintet, hostile acquisition, upper-tier institutional custom.
