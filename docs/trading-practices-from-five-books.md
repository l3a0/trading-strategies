# Trading practices from six books

The books agree on more than they dispute. Bet small against what is known, never let borrowed money force a sale, expect live results to fall short of the test, and decide beforehand what happens after a loss. [ithildin-runtime](https://github.com/l3a0/ithildin-runtime), called the platform below, runs strategies and sends their orders to the broker Alpaca. It already holds most of this as written rules. This page sorts each practice against those rules and proposes nine changes.

All nine come from the first five books. The sixth, *The Misbehavior of Markets*, was read last. It adds two rows to the practices the platform already holds and three to those it partly covers, sharpens some reasons, and calls for no tenth proposal.

Nothing here is adopted. The owner, the person who runs these repositories and decides what is tested, bought and traded, rules on each proposal, and any that is approved is then written into the platform's own documents in general terms. The companion page, [New strategies to test, from six trading books](new-strategies-from-five-books.md), lists what to trade and explains how a citation such as `UMW b034, loc. 1148` works.

The comparison read the platform at commit `dca6315d` on 2026-12-30, and at `ad789567` for the points the sixth book raises. That covers its design document, its team charter, its CLAUDE.md and two architecture pages.

## The three to adopt first

1. **Cut size in steps as the account falls.** Today a bad day stops trading, the limit on the net position shrinks in line with the account, and a strategy on trial switches off at a loss set beforehand. But a strategy's own size is a fixed dollar amount, so it changes only once that limit binds. Nothing cuts size because the whole account has fallen slowly. Proposal 1 adds the steps.
2. **Know the free cash left after a bad day.** Long-Term Capital Management still had 1.5 billion dollars of capital when only 470 million of it was free to meet losses (WGF b113, loc. 3541). Proposal 2 puts that figure on the daily report.
3. **Have a tested way to close positions when the platform is down.** A computer shutdown caught one trader in the middle of a trade, and the risk manager's desk was the way out (UMW b081, loc. 3239). Proposal 3 covers the case where the platform's own closing order cannot run.

## Five of the platform's words

1. A **sample** is a set of trades whose size, measures and limits are fixed before the first one, and which are judged together at the end.
2. The **gate** is the check every order passes before it can reach the broker.
3. An **adding order** opens or enlarges a position. A closing order only shrinks one.
4. **Shadow** runs a strategy on live prices and sends nothing. Paper sends its orders to a practice account.
5. The **board** is a panel of AI advisers that the owner consults on money and risk before live trading. It advises, and the owner decides.

## Already a rule on the platform

**Table:** Practices the platform already holds

| Practice | Books | Where the platform holds it |
| --- | --- | --- |
| Do not bet without an edge | (FF b044, p. 72), and Thorp's work throughout | Only results on unseen data after costs promote a strategy, in [Research pins](https://github.com/l3a0/ithildin-runtime/blob/main/CLAUDE.md#research-pins) |
| Decide the largest fall you can bear before trading | (UMW b101, loc. 4105) | The owner writes the figure down privately before the first live trade, in [A result is measured against the risk it took, and size answers to what the owner can bear](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-measured-against-the-risk-it-took-and-size-answers-to-what-the-owner-can-bear) |
| Shut a trader off at a set loss | (UMW b059, loc. 2255) | [The daily loss stop](https://github.com/l3a0/ithildin-runtime/blob/main/docs/architecture/06-runtime.md#the-daily-loss-stop) stays shut until a person clears it |
| Do not raise size after a run of wins | (UMW b068, loc. 2697) | Rule 5 of [A strategy is judged over a sample, and runs unchanged through it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-strategy-is-judged-over-a-sample-and-runs-unchanged-through-it) needs a rule or evidence set out before the wins |
| Do not refit a method to its latest losses | (UMW b024, loc. 690; UMW b030, loc. 985) | A changed rule closes the sample and counts as one more try, in the same section |
| Do not override the model, and record it when you do | (ZUCK b077, loc. 2410) | A person's act is recorded with its reason and scored apart, in the same section |
| Judge a losing stretch against the range the test showed | (ZUCK b126, loc. 4090) | The range of falls and losing streaks is registered before the sample opens, in the same section |
| Judge the decision and not its outcome | (UMW b071, loc. 2832) | Rule 5 of [A result is read against the luck that could have produced it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-read-against-the-luck-that-could-have-produced-it) asks the same questions after a win and a loss |
| Know why a price gap exists, and who loses to you | (WGF b034, loc. 882; ZUCK b077, loc. 2410) | A strategy names the other side and what forces the gap to close, in [A fill is measured from the decision, and a position depends on a market it does not control](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-fill-is-measured-from-the-decision-and-a-position-depends-on-a-market-it-does-not-control) |
| Compare live fills with a model that has no costs | (ZUCK b076, loc. 2374) | The same section measures each fill from the price the decision read |
| Compare live results with the simulator, and suspect a bug | (ZUCK b092, loc. 2938; ZUCK b095, loc. 3048) | Shadow and paper orders must match a replay, in the charter's [5. Release](https://github.com/l3a0/ithildin-runtime/blob/main/docs/team-charter.md#5-release) |
| Test on every name that existed, dead ones included | (AFML b107, loc. 4126) | Rule 2 of [A result is read against the luck that could have produced it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-read-against-the-luck-that-could-have-produced-it) |
| Show how a result changes when trading costs more | (AFML b138, loc. 5350) | A quoted backtest names its cost and shows a higher one too, in rule 3 of [A backtest names what it could not have traded, and each model states how it fails](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-backtest-names-what-it-could-not-have-traded-and-each-model-states-how-it-fails) |
| Never assume a trade at the price that triggered it, because prices jump past it | (MIS b124, loc. 3212; MIS b125, loc. 3246) | Rule 1 of [A backtest names what it could not have traded, and each model states how it fails](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-backtest-names-what-it-could-not-have-traded-and-each-model-states-how-it-fails) names any fill a live order could not have reached |
| Expect bad days to come together, and keep them together when testing | (MIS b106, loc. 2777; MIS b142, loc. 3772) | A test that reshuffles past days to see what luck could do moves them in blocks, or says why single days are enough, in rule 2 of [A backtest is judged against its position bias, and a significance test is built where its null holds](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-backtest-is-judged-against-its-position-bias-and-a-significance-test-is-built-where-its-null-holds) |
| Know how every position ends, and what bounds it if that exit never comes | (AFML b045, loc. 1892) | A strategy states both before its sample opens, in rule 3 of [A result is measured against the risk it took, and size answers to what the owner can bear](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-measured-against-the-risk-it-took-and-size-answers-to-what-the-owner-can-bear) |
| Move from test to paper to a small live size | (AFML b020, loc. 809) | The charter's [5. Release](https://github.com/l3a0/ithildin-runtime/blob/main/docs/team-charter.md#5-release) |
| Let someone who does not take the risk say no | (WGF b042, loc. 1183; WGF b136, loc. 4349) | Reviewers with vetoes in [4. Review](https://github.com/l3a0/ithildin-runtime/blob/main/docs/team-charter.md#4-review), and one gate that every order passes |

## Partly covered

**Table:** Practices the platform holds in part

| Practice | Books | What the platform does | What is missing |
| --- | --- | --- | --- |
| Use well under the full Kelly bet, the size that grows money fastest if the odds are known exactly | (FF b132, p. 229; FF b133, p. 231) | A size proposal shows its multiple of Kelly and flags anything above half, in [A backtest uses nothing it could not have known, and each figure it quotes has one definition](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-backtest-uses-nothing-it-could-not-have-known-and-each-figure-it-quotes-has-one-definition) | Nothing stops a size above half. The platform rejected a limit on purpose, and this page does not reopen it |
| Assume that all positions lose together in a crisis | (WGF b112, loc. 3504; UMW b049, loc. 1820; MIS b062, loc. 1659) | A second position in one account adds a total of worst losses to the daily report, and the owner decides on a limit then | What the loss does to free cash. See proposal 2 |
| Plan for a move worse than any on record | (MIS b142, loc. 3772), which sees no limit to how bad a loss can get | The limit on the net position is set so that one leg left alone loses 5 percent of the account at the worst move on record. Before live trading the board, the panel of advisers that weighs such a step, states that a larger jump, or a position held longer than two sessions, can lose more. That is rule 6 of [A strategy is judged over a sample, and runs unchanged through it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-strategy-is-judged-over-a-sample-and-runs-unchanged-through-it) | How much more. At twice the worst move one leg would lose about 10 percent, and a pair whose two sides both lose would lose more. It is a figure to ask the board for then. It changes no limit, so it is not a proposal |
| Hold less while prices are wild | (MIS b130, loc. 3405) | The net limit falls once a person has measured a larger record move and released it, and not by itself. A very large move raises an alert, and too wide a gap between the buying and selling price stops a decision | A size that falls as volatility rises. Published tests disagree on whether that pays, as [the companion page](new-strategies-from-five-books.md#what-the-misbehavior-of-markets-added) shows, so nothing is proposed. Proposal 1 cuts size on losses instead |
| Simulate thousands of possible price paths and look at the worst | (MIS b139, loc. 3683) | A size proposal shuffles the daily results of its test, in blocks of days, and shows how far the worst fall moves, in rule 4 of [A result is measured against the risk it took, and size answers to what the owner can bear](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-measured-against-the-risk-it-took-and-size-answers-to-what-the-owner-can-bear) | Days worse than any that happened, since reordering invents none. The figure in the row on a move worse than any on record covers that with less machinery |
| Bet a share of what the account holds now, so losses shrink the next bet | (FF b059, p. 98) | The net limit is a share of the account's value and shrinks with it, in [Strategies, schedules and decisions](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#strategies-schedules-and-decisions) | The size itself, which is a fixed dollar amount under that limit. See proposal 1 |
| Hold enough cash that a lender or broker cannot force a sale | (WGF b034, loc. 882; WGF b058, loc. 1664; ZUCK b123, loc. 3981) | A statement before live trading gives the margin a large move would demand | A daily figure. See proposal 2 |
| Treat the broker as a risk | (ZUCK b060, loc. 1844) | The same statement says what protects the assets if the broker fails | A second broker. At today's size the cost of one outweighs the gain |
| Cap size by what the market can absorb | (WGF b066, loc. 1920) | The design has the daily report show the platform's share of each instrument's volume. The report does not carry it yet | A share past which the report warns. See proposal 5 |
| Prefer trades with a date that forces prices together | (FF b169, p. 297; WGF b039, loc. 1070) | A strategy says whether anything forces the gap to close | The date itself. One added sentence would do, and it matters to the first strategy on the companion page |
| Keep every trade, sorted by kind | (UMW b033, loc. 1111; UMW b159, loc. 6540) | The journal keeps every order and result | A split by long and short. See proposal 7 |
| Expect to be copied | (ZUCK b079, loc. 2484; WGF b064, loc. 1853) | The platform's rule since 2026-12-28 keeps a new strategy out of public pages. The ideas on the companion page come from published books, and the owner chose to publish them | A check for others in the same trade. See proposal 5 |
| Treat the time and price of an order as part of the edge | (UMW b163, loc. 6723; UMW b091, loc. 3649) | A strategy's decision time is fixed, and each fill is measured from the price the decision read | A limit, set before a trade on news, on how much worse the fill may be than that price. No strategy trades news today, so this can wait for one that does |
| Know the chance that a strategy misses its target | (AFML b147, loc. 5730; AFML b148, loc. 5772) | Results report the size and number of wins and losses. The charter leaves the formula out in [What this charter leaves out](https://github.com/l3a0/ithildin-runtime/blob/main/docs/team-charter.md#what-this-charter-leaves-out) | Nothing worth adding. The book's own code has an error, described on the companion page |

## Not covered and worth adopting

The nine proposals are in order of how much they protect. Each one gives the exact change and its price.

### Proposal 1: cut size in steps as the account falls

**Practice.** Halve the size after a set fall, halve it again after a deeper one, then stop.

**Books.** Daljit Dhaliwal's steps are a fall of 5 percent, then 8, then a stop at 15 (UMW b101, loc. 4105). Peter Brandt cuts size and keeps the method (UMW b030, loc. 985). Amrit Sall cuts size too, with one exception. About ten times a year a trade lines up exactly, and those get full size even in a losing stretch (UMW b078, loc. 3094). At half the Kelly bet the chance of losing half before doubling is 1 in 9, against 1 in 3 at the full bet (FF b132, p. 229; FF b133, p. 231), so smaller bets change the odds of a deep fall a great deal.

**What exists.** The net limit is a share of the account's value, so it shrinks as the account does. Each strategy's size is a fixed dollar amount below it. The retiring check switches off a strategy on trial once its loss reaches a figure registered beforehand. The daily loss stop covers one day.

**The change.** Add to rule 4 of [A result is measured against the risk it took, and size answers to what the owner can bear](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-measured-against-the-risk-it-took-and-size-answers-to-what-the-owner-can-bear): "The owner writes two falls smaller than the largest acceptable one. When the account's marked value has fallen from its peak by the first, the gate holds every strategy on the account to half its size. At the second, it holds them to a quarter. When the fall cannot be worked out, adding orders stop. Size returns only on the owner's act, no higher than it was, and the next cut then comes only at a deeper fall. Both steps apply afresh once the account passes its old peak." The two figures stay private, as the largest fall does now. Rule 4 says today that nothing stops trading at the largest fall unless the board's sitting before live trading adds a stop. This proposal leaves that stop to the sitting.

**The price.** Two more numbers to choose, one more limit in the gate, and tests. A strategy that recovers earns back less, because it is small when it turns. A sample stays open through a cut and through the owner's return to the earlier size, under the platform's present rule on tightened limits. An open position can also carry the account past the second figure, because the steps shrink new orders and sell nothing. After a return from the second step, no further step cuts size until the account passes its old peak. The board should take the steps up at the same sitting as the stop. The daily report already works out the fall from the peak, so the measure exists.

### Proposal 2: show the free cash left after a bad day

**Practice.** Track the cash that is free to meet losses apart from the account's value.

**Books.** The 1.5 billion and 470 million dollars above (WGF b113, loc. 3541). Paying 2.7 billion dollars back to investors raised the same fund's borrowing from 18 to 28 times its capital (WGF b076, loc. 2293). Renaissance worked from charts of the levels at which lenders would call in 2007 (ZUCK b123, loc. 3981).

**The change.** Add to rule 5 of the same section: "The daily report shows the account's free cash now, and what would remain if every open position took its worst loss on one day and the broker asked for the margin that move would demand. Free cash is the account's marked value less the margin the broker's rules ask for. A figure that cannot be worked out shows as missing and never as zero. The owner is alerted when the second figure is below zero or missing."

**The price.** Rule 5 says today that no figure on this report alerts anyone by itself, so the alert is an exception to it. The figure warns, and refuses no order. The broker's margin rules have to be kept as dated data and read again when they change. Marked value is used rather than cash, because the cash from a short sale would hide a margin call. With one small hedged position the figure will look dull. It starts to matter with the second strategy or any short option.

### Proposal 3: a tested way to close positions when the platform is down

**Practice.** Have a second way out that does not depend on the machine that failed.

**Books.** The shutdown above (UMW b081, loc. 3239).

**What exists.** A machine that dies is replaced without a person, and the new one takes over the account once the old one's hold on it, called a lease, runs out. The kill switch cancels orders and sells nothing. A person's closing order through the risk gate is planned in [ithildin-runtime #738](https://github.com/l3a0/ithildin-runtime/issues/738) and must be drilled before live trading. The owner ruled that nobody closes a live position by hand at the broker's site, so that every order passes the gate.

**The change.** Keep that ruling. Add to the ninth condition in the charter's [5. Release](https://github.com/l3a0/ithildin-runtime/blob/main/docs/team-charter.md#5-release): "The drill also runs with the platform's machine stopped, from a second machine that first takes over the account's lease, through the same gate and journal. The issue states which failures it cannot survive, such as storage or the broker being down, no fresh price, or a halt that also holds a closing order, and what the position could lose while they last."

**The price.** The first question is what a second machine adds to the automatic replacement. The answer is time, and cover for a fault that the replacement would share. A second machine needs a broker key for the length of the act, which is one more place a key can leak. The security reviewer would have to accept how it is issued and removed. If storage is down, no order can be journaled, so the ruling leaves the position open. The owner would be accepting that in writing.

### Proposal 4: write down how far live results should fall short

**Practice.** Expect less than the test showed, and size for the smaller figure.

**Books.** Marsten Parker's tests show 50 to 100 percent a year and live trading about 20 (UMW b169, loc. 6987). Two of Renaissance's stock systems looked good in simulation and fell short live, and in one a bug was part of the cause (ZUCK b092, loc. 2938; ZUCK b095, loc. 3048). Outside the books, [McLean and Pontiff](https://www.gwern.net/doc/economics/2016-mclean.pdf) found that published effects shrank 26 percent on new data and 58 percent after publication.

**The change.** Add to the list of what a sample registers, in rule 2 of [A strategy is judged over a sample, and runs unchanged through it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-strategy-is-judged-over-a-sample-and-runs-unchanged-through-it): "The share of the tested result the live result is expected to keep, with its reason. The length of the sample is worked out from the smaller figure."

**The price.** Longer samples. Expecting half the effect takes about four times as many independent trades to see it.

### Proposal 5: check who else is in the trade

**Practice.** Before live trading, ask who holds the same position and what happens if they all leave at once.

**Books.** Rivals held about a quarter of Renaissance's positions in 2007 (ZUCK b124, loc. 4018). Other desks owned what Long-Term Capital Management owned (WGF b082, loc. 2471), and copying had already shrunk its gains (WGF b064, loc. 1853). The euro trade was right in the end and still ruined those who had to sell in 1998 (UMW b041, loc. 1452).

**The change.** Add to the statement written before live trading, in [A fill is measured from the decision, and a position depends on a market it does not control](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-fill-is-measured-from-the-decision-and-a-position-depends-on-a-market-it-does-not-control): "Who else is likely to hold this position, from public sources, and how many sessions it would take to close at a share of the usual volume that the owner writes down. The daily report warns when a position passes that share."

**The price.** Part of the answer is judgement, since public holdings data is late and incomplete. The report's volume share has to be built first. At today's size the second half will read as less than one session.

### Proposal 6: cap a single company's share as if it could go to zero

**Practice.** Size a single stock so that losing all of it is bearable.

**Books.** Parker kept each position under 10 percent of the account and later cut that to 5 (UMW b164, loc. 6766; UMW b171, loc. 7060).

**The change.** The stress move is the worst move a limit assumes, measured from history. Add to its rule in [Strategies, schedules and decisions](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#strategies-schedules-and-decisions), before any strategy trades a single company: "For a long position in a single company's share, the stress move is 100 percent or the largest move on record, whichever is greater. The owner also writes a limit for each company. No short position in a single company opens until a figure for shorts is written."

**The price.** The limit on an account's net position is one figure for the whole account, set by the largest stress move among its strategies. With the share now allowed at 5 percent, one strategy in single companies would hold every strategy on that account to at most 5 percent net, together. So such a strategy needs an account of its own. Even there, ten blank-check companies would share the 5 percent. A smaller stress move for those companies would raise a limit, so it is the owner's to write, on evidence named beforehand. The change costs nothing today, because the platform trades only funds.

### Proposal 7: report long and short trades apart

**Practice.** Split each result by long and short before trusting the total.

**Books.** Parker keeps every trade by system and by side (UMW b159, loc. 6540), and found that buying falls and shorting rises did not protect each other (UMW b165, loc. 6813). Brandt regrets not sorting his trades by kind (UMW b033, loc. 1111).

**The change.** Add to what a sample's report gives, in rule 2 of [A result is measured against the risk it took, and size answers to what the owner can bear](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-result-is-measured-against-the-risk-it-took-and-size-answers-to-what-the-owner-can-bear): "The average result per trade and the count, for longs and shorts apart, labelled exploratory."

**The price.** Each half has fewer trades, so it shows less than it seems to. The label is there because picking the better half afterwards would be one more try.

### Proposal 8: limit re-entry after a losing exit

**Practice.** Do not try to win a loss back in the same market on the same day.

**Books.** John Netto turned a 14,000 dollar loss into 63,000 over five trades in one day, and only the first fitted his method (UMW b109, loc. 4438; UMW b115, loc. 4700).

**The change.** Add to rule 1 of [A strategy is judged over a sample, and runs unchanged through it](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#a-strategy-is-judged-over-a-sample-and-runs-unchanged-through-it): "A strategy that can trade an instrument more than once a session states how many losing exits end its adding orders there for that session. Closing orders still go."

**The price.** One setting to choose, which counts as a try if it is tuned. Today only `drill_rest`, the strategy that tests the platform with one share, decides more than once a session. The rule should exempt it, since it does not trade to make money, and can then wait for the first strategy that does.

### Proposal 9: keep living money and loans outside the account

**Practice.** Never borrow to add to a strategy that already borrows, and keep enough outside it to live on.

**Books.** Lawrence Hilibrand, a partner in Long-Term Capital Management, had stakes in the fund and still borrowed 24 million dollars against them (WGF b070, loc. 2067). He ended broke and owing that sum (WGF b129, loc. 4098). Brandt warns against trading money whose loss would change your life (UMW b030, loc. 985).

**The change.** Add to the private brief the owner writes before the board sits: "The account holds no borrowed money, and its loss in full would not change how the owner lives." The public record says only that the line is written.

**The price.** None in code. Nothing can check a loan taken outside the account. Borrowing inside it does leave a trace, because the journal records the interest the broker charges. The line may also rule out futures and short positions, which rest on margin, so the owner should say whether margin counts as borrowed money.

## Rejected

**Table:** Practices from the books that should not be adopted

| Practice | Books | Why not |
| --- | --- | --- |
| Put a price stop on every trade | (UMW b049, loc. 1820) | Parker found that any stop, even at 20 percent, ruined his buying of falls (UMW b164, loc. 6766). A fast market also runs past a stop before the broker can sell (MIS b023, loc. 535). The platform rejected one for its first strategy in [Considered and rejected](https://github.com/l3a0/ithildin-runtime/blob/main/docs/design.md#considered-and-rejected). A strategy that chases trends may still state one of its own |
| Never use a stop, and add to a loser | (UMW b149, loc. 6165) | It worked for one trader who knows each company well. Added to code, it raises the worst loss just as the evidence turns |
| Leave any loser on Friday, or use a three-day stop | (UMW b033, loc. 1111; UMW b025, loc. 741) | They are one trader's habits, never tested on their own. Each would be a new version of a strategy and has to earn its place as one |
| Switch a system off when its own results fall below their 200-day average | (UMW b167, loc. 6904) | Parker used it once, on a system 32 percent below its peak. The result that retires a strategy, registered beforehand, does the job without a second rule tuned on the same trades |
| Use value at risk as a limit | (WGF b091, loc. 2775; WGF b139, loc. 4420) | It says how often a loss passes a line and not how far past it goes (MIS b142, loc. 3772). The model allowed 35 million dollars in a day and the fund lost 553 million. Jason Shapiro rejects it too (UMW b049, loc. 1820). The platform's worst move from history is blunter and safer |
| Bet the full Kelly amount | (FF b059, p. 98) | There is an even chance of losing half at some point (FF b131, p. 228), and the odds are never known exactly |
| Borrow more as the gaps narrow | (WGF b136, loc. 4349) | It lifts the risk as the reward shrinks. The book gives it as the mistake that sank the fund |
| Let judgement override the rules when it feels strong | (UMW b045, loc. 1629) | Shapiro's overrides made money by his own account, and nobody can check that. The platform records an override and scores it apart, which is the way to find out |
| Take the book's own thresholds as the platform's | (UMW b034, loc. 1148; UMW b101, loc. 4105) | Brandt's 0.5 to 0.6 percent a trade and Dhaliwal's 5, 8 and 15 percent suit their markets and holding times. Proposal 1 takes the steps and leaves the numbers to the owner |

## Where the books disagree

**Table:** Questions on which the books give opposite advice

| Question | One side | The other | What decides it here |
| --- | --- | --- | --- |
| Do stops help? | Shapiro and Brandt never trade without one (UMW b049, loc. 1820; UMW b034, loc. 1148) | Parker says they ruin buying after a fall (UMW b164, loc. 6766), and Camillo uses none (UMW b149, loc. 6165). *The Misbehavior of Markets* adds that a stop can fill far from its price (MIS b023, loc. 535) | The kind of strategy. Each states its exit and its worst loss before it trades |
| Cut in a crisis, or trust the model? | Simons cut in August 2007 (ZUCK b123, loc. 3981) | Brown and Mercer wanted to trust the models (ZUCK b123, loc. 3981) | Survival. A rule written beforehand, as in proposal 1, removes the argument |
| Is Kelly the right goal? | Latané favored betting for the fastest growth (FF b120, p. 209), and so did Thorp for those who can bear the swings (FF b133, p. 231) | Samuelson called the reasoning false (FF b120, p. 209) | Neither. The owner's largest acceptable fall sets the size |
| Cut size on every trade in a losing stretch? | Dhaliwal and Brandt do (UMW b101, loc. 4105; UMW b030, loc. 985) | Sall spares the few best trades (UMW b078, loc. 3094) | Survival again. Code cannot tell which trade is the best one |
| Does spreading bets protect? | Thorp's fund was smooth partly because of it (FF b153, p. 271) | Long-Term Capital Management's many trades fell together (WGF b112, loc. 3504). Large moves may mean holding three or four times the usual 30 stocks (MIS b138, loc. 3654), and what counts is the chance of falling together in a crash (MIS b136, loc. 3591) | Whether the same forced seller holds all of them |
| Must a signal have a reason? | Renaissance came to keep some without one (ZUCK b100, loc. 3211) | Long-Term Capital Management, at the start, wanted to know why a gap existed (WGF b034, loc. 882) | A reason raises trust and proves nothing. Only new data after costs decides |
| Can past prices forecast the next move? | Renaissance traded patterns it found in old prices (ZUCK b099, loc. 3174), and *Advances in Financial Machine Learning* says a price's memory is what gives a model its power to predict (AFML b063, loc. 2577) | Mandelbrot says the memory is real and the patterns it makes cannot be predicted (MIS b101, loc. 2650; MIS b106, loc. 2777) | Only new data after costs. Renaissance's record suggests it can be done, and says nothing on whether anyone else can do it |
| Do chart patterns mean anything? | Brandt still trades a few of them, though many have stopped working (UMW b194, loc. 8016) | Chance alone draws charts that seem to trend and cycle (MIS b022, loc. 506) | A test against random entries. [The breakouts tried here](explorations.md) did no better than chance |

## What the November reading of one book had missed

*Advances in Financial Machine Learning* had been read once already, for [ithildin-runtime PR #66](https://github.com/l3a0/ithildin-runtime/pull/66). This lighter second pass found two points worth recording.

1. The book's code for the chance that a strategy fails is wrong, as the companion page says. No platform rule uses it.
2. The book keeps some cash back for a signal that strengthens before it pays (AFML b102, loc. 3894). That matters only to a strategy that adds to positions, and none does today.
