# SOLVENCY: The Double Ledger — Corporate Edition v2.0-RC1

> **Companion strategy guide:** [The Menacing Market, Vol. I](solvency-menacing-market-vol-i.md) · [PDF](solvency-menacing-market-vol-i.pdf). AP011–AP019 and G028-C findings; no rule changes.

**Status:** Current working playtest baseline; sandbox candidate, human certification pending.  
**Canon weight:** Upper-Tier Institutional Custom (provisional, no numeric tier).  
**Primary location:** The Lodestar / World Works Corporation.  
**PDF:** [Official Playtest Rulebook and Advanced Plays, 16 pages](solvency-double-ledger-v2.0-rc1.pdf).  
**Previous edition:** [H039 v1.0-RC1, archived intact](solvency-double-ledger.md).  
**Protected mystery / route / jurisdiction impact:** None.  
**Research archive:** G027-C Corporate Dominion, retained in ChatGPT Library / Meridian Prime / SOLVENCY; `SOLVENCY_G027-C_Corporate_Dominion_Research.zip`; SHA-256 `0052335d15a8704cd01063b7ccb307803c1f222b07650164b6ccaf6449155cd3`.  
**PDF SHA-256:** `c704cdda75443423333471e6f4a9b97119fa16a2e6f68244a174d39db071669c`.


Official playtest rulebook and advanced plays | 2 December 2026 | G027-C / CR010 / CG003 | Sandbox candidate, human playtest pending.

## The corporate table
Purpose, components and the Fiscal Term

### Objective
Win individual Audits by holding the strongest solvent ledger. Win the Fiscal Term by finishing with the greatest treasury. SOLVENCY is an upper-tier casino and salon custom aboard The Lodestar; this prototype uses fictional game credits only, never money.

### Components
One classic 108-card UNO deck: 76 numerical cards (one 0 and two each 1–9 in every color), 24 colored actions (two each Skip, Reverse and Draw Two per color), four Wilds and four Wild Draw Fours. Remove all extras. Supply play credits, a round/turn counter, a dealer marker and a means of recording matching color and symbol. A neutral dealer or scorekeeper is useful.

### Fiscal Term
2–6 players. Start each treasury at 30 credits. Play at most 12 accounting periods; stop early if fewer than two eligible corporations remain. Before each round, only bankers with at least 3 credits enter, each paying 1 ante. Rotate the designated dealing seat clockwise each round, skipping ineligible seats. This seat is not necessarily the first regular trader.

### Table arrangement
Each banker has a private operational hand, two concealed numerical ledger assets and up to three exposed numerical assets. Central areas: draw pile, eligible discard pile, matching marker, three-card communal Market and shared pot. Keep treasury balances, ledger card count, exposed assets and status public; conceal operational cards and concealed assets.

> **Round objective:** highest solvent numerical total, then combination. **Session objective:** greatest remaining credits. You can win a round and still lose the Fiscal Term.

## Market Bell
Establish capital before ordinary trading

### Deal
Shuffle all 108 cards. Seat by seat from the designated dealing seat, deal two numbers face down, then five ordinary cards to each operational hand. A numerical draw takes the first numerical card from the top, preserving the order of skipped actions. Owners may inspect their own cards. The concealed pair remains permanent.

### Opening Cross
Each entrant secretly commits to one of: invest one numerical operational asset of any color (must remain solvent), draw one ordinary card, or stand. No matching marker yet exists. Reveal commitments together; place investments face up and mark stands. Distribute requested draws in a randomly selected order. Draws cannot be played immediately. Every opening commitment counts as one actual turn.

### Establish the market
Reveal one numerical card as initial matching marker, then three more numerical cards as the communal Market. Select one active banker uniformly at random as first regular trader (draw lots or use an unbiased die procedure). Start clockwise. If no active banker remains, proceed to closure; if only one remains, follow the automatic Closing Bell sequence on p. 8.

> The opening is protected: no action cards, exchange, attacks or bell calls are permitted during the Cross. Neither the dealer nor the previous winner automatically opens trading.

## Open trading
One ordinary action per turn, except specified transactions


| Action | Procedure |
| --- | --- |
| Invest | Play a matching number into exposed ledger; update marker. Zero is legal. |
| Manipulate | Play a legal action card and resolve it fully. |
| Draw | Take one ordinary card; end turn. Only if operational hand has fewer than seven cards. |
| Stand | Withdraw from ordinary trading. Remain eligible to wager and restructure at closing. |
| Sovereign Exchange | Pay one credit and swap one numerical asset with Market; optional matching compound investment. |
| Insider Trading | After first wagering, surrender a matching Reverse to close the market (p. 9). |

### Matching
Match the prevailing color or number/action symbol. Wild and Wild Draw Four are always legal; declare one of four colors. A numerical investment changes the marker to that asset’s color and value. Track marker metadata separately when the physical card is in a ledger. No UNO declarations, draw stacking or Wild Draw Four challenge.

### Ledger and hand limits
A ledger contains 2–5 numerical cards. More than 21 immediately busts; a full solvent ledger automatically stands. Exact 21 alone does not stand. The seven-card Capital Ceiling limits voluntary draws, not reclamation; a hand may exceed seven and need not discard. Do not draw again until below seven.

### Turn order
Advance to next active banker in current direction, skipping stood, folded and busted bankers. Count actual turns, not skipped seats. Never target yourself.

## Corporate conflict
Action cards and the Mandatory Asset Clause


| Card | Effect |
| --- | --- |
| Skip | Bypass next active banker; with two active players, turn returns to actor. |
| Reverse | Reverse direction. On a round that began with two entrants, also skip. May alternatively call the Closing Bell. |
| Wild | Choose any matching color. No additional exchange. |
| Draw Two (+2) | Offer two numbers to next active opponent; normally keep one. |
| Wild Draw Four (+4) | Choose color; offer four numbers to next active opponent; normally keep three. |

### Mandatory Asset Clause
Reveal the offered numbers. Required acceptance count is the lesser of normal count, open ledger slots and numbers actually offered. If accepting, the defender must include one highest-valued offered number; choose any of the tied highest cards (physical convention), then choose remaining required assets. Add all accepted cards together and assess insolvency; discard unused cards. Attack does not skip the defender’s ordinary turn.

### No target or empty offer
A played action still establishes its marker even if there is no active opponent. If no number is available, there is no numerical effect or reclamation. Short offers use only the numbers actually available.

> The defender may refuse a nonempty offer through Reclamation instead of accepting the mandatory asset. The attacker never inspects the defender’s hidden pair.

## Reclamation & takeover
The right to refuse, and the right to acquire

### Reclamation Clause
When offered at least one numerical asset by a hostile acquisition, the defender may reject the entire offer by returning exactly one previously exposed numerical asset to their private operational hand. Zero qualifies; no need to demonstrate an otherwise fatal offer. The two concealed assets cannot be reclaimed. No per-round limit, fee or lost turn. Reinvestment requires a later legal action.

### Corporate Takeover
Only when a Wild Draw Four offer is rejected via Reclamation, the attacker may immediately invest one positive-valued rejected numerical card, even if its color does not match. Must have an open ledger slot and remain at or below 21. Declining is legal. All other offered cards enter eligible discard. Draw Two gives no such reward. A takeover does not change the marker established by the Wild Draw Four. A full solvent ledger automatically stands.

### Example: the hostile dividend
Attacker holds 15. Defender holds 20, including an exposed 5. A +4 offers 2, 4, 6, 9. Defender rejects and reclaims the 5, retreating to 15. Attacker acquires the 6 directly into their ledger, reaching 21, assuming an open slot. Both remain solvent. The 2, 4 and 9 are discarded. The defender retains the 5.

> This is a compound resolution of an attack, not a second regular turn. If the defender accepts the offer, even if they bust, no takeover reward is available.

## The Sovereign Exchange
Liquidity, execution and the Capital Reserve

### Independent transaction
On your active turn, pay one credit into the communal pot and swap one numerical card in your operational hand for one face-up Market asset. Your surrendered asset occupies the vacated Market position. The acquired asset enters your hand. No partner is required. Maximum three paid exchanges per banker per round. The hand ceiling does not prohibit a one-for-one swap.

### Compound Exchange
As part of the same transaction, you may immediately invest the acquired card if it is positive, matches the pre-exchange marker, fits an available ledger slot and keeps the total at or below 21. The new investment becomes the matching marker. If you decline or are ineligible, keep the acquired card in hand; the marker remains unchanged. No routine refund. A full solvent ledger automatically stands.

### Example
With exposure 18 and blue 7 as marker, pay one credit and exchange a red 8 for a Market blue 3. Immediately invest the blue 3 to reach 21 if a slot remains. The Market now contains the red 8; the new marker is blue 3. If the acquired 3 were red and the marker blue 7, it could only enter your hand.


| Wagering status | Credits to retain after fee |
| --- | --- |
| Before Initial Commitment | 2 |
| After Initial Commitment | 1 |

> Capital Reserve: after paying the fee, retain enough uncommitted credits for each remaining possible wager. The reserve is not paid into the pot until wagered.

## Commitment
Fixed-credit wagering and the closing sequence

### Initial Commitment
After 2 × the number of round entrants actual turns (including the opening commitments), hold Initial Commitment before the next regular action, if the regular loop is still running. Check for a due first wager before applying the automatic one-active-player trigger. If no active banker remains or the round ends before the threshold, skip the initial stage; only Final Commitment is held. If one solvent banker remains, skip wagering.

### How to wager
Clockwise from the designated dealing seat for the first held stage, and its next original entrant for the second. Bypass folded or busted bankers. Each checks or opens one credit. Once opened, all other eligible bankers, including earlier checkers, call one credit or fold; the opener cannot withdraw. Standing bankers may wager. All checks end the stage. No raises, loans, side pots or house cut. All commitments are final.

### Final Commitment
After closing decisions are resolved, hold one final stage if at least two solvent, nonfolded bankers remain. If Initial Commitment was skipped, use the designated dealing seat for this first held stage. No concealed ledger cards are revealed before wagering is complete.

### Automatic closure
Close ordinary trading when zero or one active banker remains, when only one eligible solvent banker remains, or at 60 actual turns (including the Cross). A sole surviving banker wins the pot without closing transactions or a further wager. If 60 is reached, proceed directly to the Closing Bell without another ordinary action.

> Public information: keep all contributions and remaining treasuries visible. A fold ends eligibility for the current pot but does not necessarily end the corporation’s Fiscal Term.

## Insider Trading
The Reverse and the authority to close the market

### Voluntary Closing Bell
After Initial Commitment, an active banker with another active opponent may, on their turn, surrender a legally matching Reverse instead of playing it normally. Put it into eligible discard without changing the prevailing marker or direction. Count the call as one actual turn. The caller immediately certifies their ledger and cannot change it again this round. The caller may still wager. This is optional; a Reverse retains its ordinary reversal function.

### House in Order
At a voluntary or automatic Closing Bell with two or more surviving bankers, freeze the current marker. All eligible bankers secretly commit to at most one permitted action, then resolve simultaneously. No draws, attacks, market access, action cards or marker changes. The two concealed assets remain untouched. No fee for closing.


| Status at bell | Permitted final actions |
| --- | --- |
| Insider (caller) | Certify only |
| Standing, including automatic | Restructure or certify |
| Active | Capitalize, restructure or certify |
| Folded / ledger insolvent | None |

### Capitalization and restructuring
Capitalize: invest one positive matching numerical asset if a slot is available and total stays at or below 21. Restructure: return one exposed asset to hand and replace it with a matching numerical asset, maintaining ledger size and solvency. A zero replacement is permitted. Certify: no change. All choices use the same frozen marker. No one can respond to another’s choice.

> A standing banker may improve their total by replacement, but may not expand their ledger. The caller cannot do either. After resolution, proceed to Final Commitment and the Audit.

## The Audit
The combination hierarchy and exact settlement

### Numerical supremacy
After Final Commitment, lone survivor collects the pot without disclosure. Otherwise reveal all surviving ledgers, compare totals at or below 21, then combinations only on equal totals. A 21 high card beats a 20 Quintet. Folded and busted bankers cannot win.


| Rank (high to low) | Illustrative pattern |
| --- | --- |
| 9  Quintet | 4 4 4 4 4 |
| 8  Straight flush | 2 3 4, all same color |
| 7  Four of a kind | 3 3 3 3 |
| 6  Full house | 2 2 2 5 5 |
| 5  Flush | 1 3 6, all same color |
| 4  Straight | 4 5 6, mixed colors |
| 3  Three of a kind | 5 5 5 |
| 2  Two pair | 3 3 6 6 |
| 1  One pair | 7 7 2 |
| 0  High card | 2 5, mixed colors |

### Within a category
Sort groups of equal numerical value by descending group size, then descending value; compare the resulting group-value sequences at first difference. If one is an identical prefix, longer wins. Straights and straight flushes instead use only the highest number. Both require at least three distinct consecutive numbers; flush requires at least three same-color cards. No wrap or wild substitution. Colors alone never break ties.

## The two insolvencies
Settlement, survival and fiscal victory

### Pot settlement
Exact tied winners share the entire pot equally. Use exact fractional credits on a written treasury ledger: 1 credit = 60 units; a split among 2–6 divides whole-credit pot contributions exactly. For example, 7 credits split three ways gives 2 credits and 20 units each. Wagers and fees remain whole credits. No new credits enter the system. Exceptional no-winner ruling: refund each player’s own contributions (not observed in certified runs).

### Ledger insolvency
A numerical ledger above 21 disqualifies its owner immediately from ordinary trading, closure and the current Audit. The banker forfeits their committed credits and retains their uncommitted treasury. May return next accounting period if at least three credits remain.

### Corporate insolvency and bankruptcy
After the Audit, a banker with fewer than three credits is corporately insolvent and cannot enter another round. Remaining credits stay with that banker; they are not seized or redistributed. Zero credits is bankruptcy, a subset of corporate insolvency. No bailout, debt, forced merger or recapitalization in this edition.

### End of Fiscal Term
After 12 accounting periods, or when fewer than two eligible bankers remain, compare every original treasury, including retained credits of exited corporations. Highest treasury wins. Exact ties share championship. Rotate the designated dealing seat, gather all 108 cards, shuffle and reset the market, marker, turn count, statuses and exchange counters before each new round.

> Example: ledger 24 with treasury 8 is a failed round but a viable corporation. A solvent ledger 20 with treasury 2 after losing the pot is a viable ledger but an ineligible corporation.

## Advanced plays I
Defensive assets and offensive incentives

### 01  Empty Asset / Zero Shield
Concealed 9+9 and exposed zero total 18. A Draw Two offers 4 and 6. The mandatory 6 would bust you. Reclaim zero to remain at 18. The zero may later be reinvested legally. Against +4, consider that your reclamation may also enable a takeover by the attacker.

### 02  Strategic Retreat
Hidden 4+5, exposed 7+3 total 19. A Draw Two offers 6 and 8. Reclaim the 3 to preserve 16 and the higher exposed asset. Reinvestment is a future opportunity, not a guarantee.

### 03  The Accidental Gift
A four-card ledger totals 14; +4 offers 1, 2, 3, 7. One slot remains. If the defender accepts, the mandatory 7 creates a full 21 and automatic standing. Strong attacks can still complete an opponent’s ledger.

### 04  Takeover timing
At 15, a +4 might create a rejected 6 and an immediate 21. But the defender may instead accept a safe offer, denying your reward. Evaluate public ledger capacity and exposed assets before initiating the acquisition.

### 05  The Double-Ledger Ambiguity
Visible 4+4+3 could conceal 4+6 for 21 with three of a kind. Public exposure is not the actual total. Do not confuse an opponent’s exposed value with the sum of all five assets.

## Advanced plays II
Market strategy, the Insider and financial discipline

### 06  The Liquidity Trap
At 18, buying a nonmatching 3 may enable a future 21, but the fee is irrevocable and another player may close the market before you can use it. Surrendering an 8 into the Market might also give a rival precisely what they need.

### 07  The Insider’s wager
You hold 20 and a legal Reverse after Initial Commitment. Call the bell and your ledger locks. A rival at 17 may add a matching 4; a standing rival at 18 may swap an exposed 2 for a matching 5. Both could overtake you. Calling is not victory.

### 08  The House in Order
A standing five-card ledger contains hidden 5+4 and exposed green 2, yellow 3, blue 4 (18). With green 7 frozen and green 5 in hand, replace green 2 with green 5 to reach 21. Ledger size stays five. A caller could not make this replacement.

### 09  Tiebreaker
Mixed-color 7+5+9 and 6+8+3+4 both total 21. The latter is not a flush simply because two cards are red, nor a pair unless equal numbers exist. If neither hand forms a category above high card, compare group values: 9 beats 8. A genuine equal-number pair would beat high card.

### 10  Fiscal strategy
Early in a term, a credit spent on a strong exchange may be worthwhile. Near period twelve, protect a wealth lead rather than automatically chasing every round. A distressed banker should distinguish a plausible recovery from expenditure that threatens the reserve. These are strategies, not guaranteed profits.

## Official rulings
Physical procedure and edge cases

### Card circulation
Maintain the initial or action physical marker separately; when superseded, discard it. A numerical marker may live in a ledger or hand; its metadata persists until a legal new marker is established. Do not recycle player-held cards, the communal Market or the current physical marker. If the draw pile is empty, or a required numerical draw cannot find a number, combine eligible discards with the remaining draw pile and shuffle. A shortened offer uses available numbers. If an ordinary draw cannot be fulfilled, stand.

### Private verification
Owners are responsible for truthful insolvency declarations and legal opening, compound and closing transactions. In disputes a neutral dealer may privately verify concealed assets. For simultaneous choices, use a face-down selected operational card and an indicated exposed slot, or write the choice privately; reveal choices together without exposing the concealed pair. Invalid closing choices become certification; agree on this procedure before play.

### Ties, zero and status
When multiple offered cards share the highest value, the defender may select which one fulfills the mandatory requirement. The simulator selected the first highest card; the choice convention affects color-sensitive combinations and is an explicit physical-play clarification. Zero is legal for ordinary investment and reclamation, and as a closing replacement; not for takeover, compound investment or closing capitalization. A full ledger is stood, even at less than 21.

### Timing exceptions
The first wager is checked only while the regular loop still has an active banker, before the one-active trigger. If a fold leaves one solvent banker, award pot immediately. An automatic closure has no Insider; eligible rights depend solely on standing status. A bell call requires another active opponent, not merely a stood survivor.

## Table reference
Keep this page beside the communal Market


| Phase | Remember |
| --- | --- |
| 1  Capitalize | 30 credits / 12 periods / 3-credit entry / 1 ante. |
| 2  Market Bell | 2 hidden numbers + 5 operational; commit invest/draw/stand; reveal marker + 3 Market cards; random active opener. |
| 3  Trade | Match color or symbol; invest, action, draw under 7, stand or exchange. Ledger max 5, >21 bust. |
| 4  Attack | +2 offer 2 keep 1; +4 offer 4 keep 3; clamp; highest mandatory. Or reclaim one exposed asset. +4 rejection permits safe positive takeover. |
| 5  Exchange | Pay 1, swap one number; max 3 per round. Reserve 2 before first wager, 1 after. Safe positive matching immediate investment optional. |
| 6  Initial Commitment | After 2N actual turns including Cross, if regular loop continues. Check/open/call/fold 1. |
| 7  Closing Bell | Matching Reverse after first wager, or auto at <=1 active / 60 turns. Caller locks. |
| 8  House in Order | Active: add or replace or pass. Stood: replace or pass. Caller: pass. Frozen marker. |
| 9  Final Commitment | One last fixed-credit stage before reveal. Skip if lone survivor. |
| 10  Audit | Highest total <=21; category then group values; exact ties split. Below 3 credits after settlement: corporate exit. |

## Release record
Research baseline and physical playtest checklist

### Selected lineage
H039/G010-C remains the archived v1.0-RC1. This edition consolidates H050 Capital Ceiling; G013–G014 Market Bell; G016–G017 Mandatory Asset; G019 Corporate Takeover; G021–G022 matching Compound Exchange; G024–G025 gated Reverse and CG003 governance; G026 CR010 Fiscal Term and Capital Reserve; G027 two insolvencies. No private mergers, unrestricted compound investments, routine refunds, bailouts or wealth targeting.

### Evidence and scope
Project-reported cumulative executions through G027-C: 867,533, including dependent comparisons and replays. G027-C reported 4,800 sessions / 57,600 rounds and 585,271 card-ledger plus 642,871 bankroll checks, no reported integrity failures. The inherited base configuration uses H050 / cross / random / selective / four_invest / fee / match / last / reverse_gate / stood_replace / reserve. Human enjoyment and optimal strategy are not established.

### Publication conventions
This rulebook permits human choices that bots selected heuristically (including optional investments). Opening investments must be solvent; tied highest offers are defender-selected, exact credits use 60 units, private verification and invalid closing handling are physical conventions. These are not separately certified. The simulation uses a three-fee limit and leaves the takeover marker unchanged. The H128 branch is not incorporated or substituted.

### Human playtest record
Record player count and period count, time per round, disputes, attack/market/closing frequency, whether a bell call felt meaningful, early stands, ledger busts, corporate exits, champion treasury, and whether players would willingly replay. Prioritize readability and enjoyment before further mutations.

> Status: official working playtest rules, not final balance certification or promotion to main Meridian Prime canon. Upper-Tier Institutional Custom, provisional sandbox classification.