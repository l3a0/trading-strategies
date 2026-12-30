# New strategies to test, from six trading books

Six trading books were read in December 2026 for rules worth testing. Eight ideas could be tested, and neither this repository nor [quantitative-trading](https://github.com/l3a0/quantitative-trading) has tested them yet. None is proven, and only one has a record of real money made after costs and fees. No backtest was run, no price was loaded and no test was registered for this page.

All eight ideas come from the first five books. The sixth, *The Misbehavior of Markets*, was read last and [added nothing it would be useful to test now](#what-the-misbehavior-of-markets-added). The file name still says five, so that links to it keep working.

The companion page, [Trading practices from six books](trading-practices-from-five-books.md), holds what the same books say about size, risk and discipline. Two names recur below. The platform is [ithildin-runtime](https://github.com/l3a0/ithildin-runtime), which runs strategies and sends their orders to the broker Alpaca. The owner is the person who runs these repositories and decides what is tested, bought and traded.

## What to test first

Three candidates are worth a test, in this order. The order puts evidence of profit after costs first, and then asks whether the years nobody has looked at are enough to give an answer.

1. **Blank-check companies bought below their cash value.** A holder can hand the share back for cash until a set day before the merger closes. The loss is small only while that right can be used. If the broker does not pass the request on, or the exit is missed, it is whatever the market pays, and holders who stayed through a merger lost about half on average.
2. **Commodity futures that hedgers have just bought.** Speculators in a hurry seem to pay hedgers for taking the other side.
3. **Friday's breakout, held to Monday.** Traders who will not hold over a weekend may pay those who will.

If only one is run, run the first. The other two need paid data and stand a poor chance of a clear pass. The first one's chance is unknown, but its data may be free and it has the best evidence.

**Table:** The three tests proposed, and what each needs

| Candidate | What would end it on the years read | Years to read | Years to hold back | Versions tried | Data cost |
| --- | --- | --- | --- | --- | --- |
| Blank-check companies | Purchases from 2021 to 2023 earn no more than Treasury bills after spreads | Prices from 2010 to 2023 | Prices from January 2024 on | 6 | 0 dollars if the Alpha Vantage key covers delisted names, which is unchecked |
| Hedgers' purchases | The gap between the two groups from July 2012 on is no larger than the cost of trading them | 1994 to 2020 | 2021 on | 3 | About 270 dollars a year for futures prices |
| Friday's breakout | The weekend move after a Friday high or low is no larger than the cost of one round trip | 1995 to 2009 | From 2010 to 2020 on, as test 3 explains | 6 on futures and 6 on SPY | The same 270 dollars, paid once for both |

The 21 versions are tries on years already read. They add to the count of tries, and none of them is a verdict. Each candidate goes through four steps.

1. **Pick one version**, the one with the best score after costs.
2. **End the idea** if that version meets the ending rule in the table, or if most of the other versions earn less than Treasury bills after costs. One good version among bad ones is likely to be luck.
3. **Check that a final test could settle it.** The picked version needs a yearly return, above cash and after costs, that is large beside its yearly volatility. That ratio is called the Sharpe ratio. It has to be at least as high as the one that gives the final test even odds. That is 1.60 for blank-check companies bought from 2021 to 2023, 1.14 for hedgers' purchases from July 2012 to 2020, and 0.69 to 1.07 for Friday's breakout from 1995 to 2009. The best of several versions reads high by luck, so one that only just clears this has less than an even chance.
4. **Test that version once** on the years held back. Missing the pass mark ends the idea.

Four facts bear on all three.

1. **The pass mark rises with each test.** The next test is the eighth, at a score of 2.77. The ninth is at 2.80, and the same formula gives 2.84 for the tenth. [The tests in the count](https://github.com/l3a0/quantitative-trading/blob/main/docs/candidate-ranking.md#the-tests-in-the-count) holds the rule and the list. The score is the average return divided by its uncertainty, called a t-statistic.
2. **The held-back years are written down first.** They go on the platform's list of held-back prices before any search loads a price for the idea, and each later load of them is recorded, as [the runbook](https://github.com/l3a0/ithildin-runtime/blob/main/docs/what-a-person-runs.md#hold-out-a-window-and-load-one) describes. That list already holds GLD and USO, the gold and oil funds, from 2012-04-10 to 2026-09-03. [The test they were held for](https://github.com/l3a0/ithildin-runtime/blob/main/docs/research-log.md#entry-2-the-one-test-of-chan_bollinger-on-2012-to-2026) has run, so those years are used up.
3. **Buying data is the owner's decision.** The futures price is the one the [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md) quotes, and it was not checked again.
4. **Each test needs its own registration.** That is a file, committed before the test runs, that fixes the rule, the measure and the length. This page proposes. It registers nothing.

### Test 1: blank-check companies

**Work on paper first.** Build a table from company filings of every such company listed from 2010 on, with its cash per share, its final deadline, the last day to hand shares back, its merger date and its outcome. Record the day each date and each trust value became public, because deadlines are often extended by a vote and a table of final dates would let the test see the future. Then check that the price source lists the names that no longer trade. Neither step needs a price.

**Years to read.** Run six versions on prices from 2010 to the end of 2023. They are two entry rules times three exits.

1. The first entry buys at or below cash value. The second buys only when the gain up to cash value works out to at least one point a year more than Treasury bills pay.
2. The first exit is the first close 5 percent above cash value. The second is the first close 10 percent above it. The third waits.
3. All three sell, at the latest, five trading days before the last day to hand shares back for the merger, or before the company's final deadline if no such day has been set. The dates are those public on that day. The right to the cash ends on that last day, which comes before the merger closes.

Every sale is at the market price, because the account may not be able to redeem. Before each purchase, count the days in the last three months on which the share did not trade, and skip it if there were many. Keep a share already bought, and report how often it did not trade. An old price that stays still makes the volatility look small and the Sharpe ratio look large. A company still open at the end of 2023 is valued at its last price that year and counted as open. Valuing it at its cash value would book a gain nobody had earned.

**Stop early if** purchases from 2021 to 2023 earn no more than Treasury bills after spreads. Those are the years most like today.

**Held-back test.** One version runs once on prices from January 2024 on, and the measure is the monthly return above Treasury bills. At the end of 2026 that is three years, so an even chance of passing needs a Sharpe ratio of 1.60. That is high for most rules. It is possible for one that sits near cash with little movement, and nobody has measured it.

**What is already known about the held-back years.** This search read summary figures for them, so they are not wholly unseen. [Slides from June 2025](https://files.spacresearch.com/cdn/2025/06/1750608521854sa_SPAC_Conference_Slides_2025.pdf) say yields have fallen lately and that on average 95 percent or more of shares are redeemed. [A June 2026 letter](https://files.spacresearch.com/cdn/2026/06/Letter%2025%20-%20June%203%202026.pdf) says about 15 mergers closed so far that year and their shares averaged near 10.59 dollars, a better showing than in recent years. The thesis cited below follows companies to May 2025. The registration has to say so.

### Test 2: hedgers' purchases

**Years to read.** Run three versions on 1994 to 2020. One splits the markets into halves, one compares the top and bottom fifths, and one trades the fifths only where speculators already hold an extreme position, taken here as the top or bottom tenth of that market's last three years. The third is the nearest to the book's own idea.

Enter at the close on the first trading day after the report is out, which is usually Monday. Use the day each report was really released, since government shutdowns have delayed some. Leave out every commodity whose own prices, or whose fund's, an earlier study has read past 2020. Four were found: gasoline and natural gas, [read to April 2024](https://github.com/l3a0/quantitative-trading/blob/main/data/README.md), and gold and crude oil, read into the autumn of 2026 through their funds. Check for others before any price is loaded. Two of the four are among the largest markets, so leaving them out makes the test weaker.

**Stop early if** the gap after real spreads is not positive from July 2012 to 2020. The first paper's draft ended in June 2012.

**Held-back test.** One version runs once on 2021 to 2026, which is six years. The years start there because a [slide deck on a later study](https://business.ucdenver.edu/jpmorgancenter/content/marechal-2022) already shows this measure for 1994 to 2020.

**This test will probably fail even if the effect is real.** The first draft's gap works out to a Sharpe ratio near 0.68 before costs, and six years need 1.14 for even odds. The chance of a pass is about 13 in 100 before costs. Costs lower it further. So the useful part is the work on the years read. It answers whether anything is left after costs, which no study read here has done.

### Test 3: Friday's breakout

**Years to read.** Run six versions on about 30 futures markets from 1995 to 2009. They are three lookbacks for a new high or low, of 1, 4 and 13 weeks, times two exits, Monday's open and Monday's close. The book says the move runs into early Tuesday. A Tuesday exit is left out to keep the count of versions down.

SPY's daily prices are in hand, so run the same six on SPY from 1995 to 2009 first. They count as six more tries. If all six lose after costs, stop there and save the data money for this test. The version to carry forward is picked from the six on futures alone.

**The price paid.** No order can fill at the Friday close that triggers it. Daily prices therefore flatter the rule. On SPY that is acceptable for a first look, since a rule that fails with a flattering price has failed. On futures, work out the breakout from a price taken shortly before the close, and leave out any market with no such price.

**Stop early if** the average weekend move in the breakout's direction is smaller than one round trip's cost.

**Held-back test.** One version runs once on futures only, because SPY's later years have already been read. Leave out the S&P 500 future for the same reason, and every other future whose own prices, or whose fund's, an earlier study has read past 2009. Those found are the Nasdaq-100, Russell 2000 and emerging markets stock indexes, Treasury bonds and notes, the Canadian and Australian dollars, and test 2's four commodities. Check for others in the same way.

A 2020 paper on the [weekend effect in futures markets](https://econpapers.repec.org/RePEc:wly:jfutmk:v:40:y:2020:i:3:p:479-500) may cover some of these years, and only its abstract was read. Read its sample period first. Hold back the years after it ends, starting no earlier than 2010. With 2010 on there are 17 years, and even odds need a Sharpe ratio of 0.69. With 2020 on there are seven, and they need 1.07.

The evidence is the weakest of the three, and [an exploratory study here](explorations.md) lowers it further. Buying a new 20-, 40- or 100-day high, or shorting a new low, on eight stocks and funds did no better than entering at random. It held for 5 to 20 sessions from any weekday, so it did not test a weekend. This one is chosen because it costs little more once the futures prices are bought for test 2.

### Why the second-ranked idea is not among them

Holding stocks on economic news days has the longest evidence on this page. But the published studies run to August 2023, which leaves 3.3 years, and earlier work has already loaded SPY's prices for those. At a Sharpe ratio of 0.50 after costs, the chance of passing on those years is about 3 percent, and even odds would take about 31 years. A test would spend a number and settle nothing. Work on the years already studied would add little either, since the cost of trading SPY is small and known. That is the difference from the hedgers' idea, where costs are the open question. It is better read as a way of holding stock market risk on fewer days, and the owner can weigh it as that.

## How to read a citation

A mark such as `UMW b132, loc. 5424` names the book, the screen of the book's full text, and the Kindle location. Locations are estimated between known points and good to about one screen. *Fortune's Formula* has page numbers instead.

**Table:** The books, and how much of each was read

| Mark | Book | Read |
| --- | --- | --- |
| UMW | *Unknown Market Wizards*, Jack Schwager | All, with the owner's highlights |
| FF | *Fortune's Formula*, William Poundstone | All but the endnotes, with the highlights |
| ZUCK | *The Man Who Solved the Market*, Gregory Zuckerman | All, with the highlights |
| WGF | *When Genius Failed*, Roger Lowenstein | All, with the highlights |
| AFML | *Advances in Financial Machine Learning*, Marcos López de Prado | A lighter pass, because [ithildin-runtime PR #66](https://github.com/l3a0/ithildin-runtime/pull/66) already took its rules |
| MIS | *The Misbehavior of Markets*, Benoit Mandelbrot and Richard Hudson | All, with the highlights |

"Claimed" below means the trader's or author's word. "Documented" means a published study or a filed fund report. The traders' records in *Unknown Market Wizards* are mostly not stated as audited, and its follow-up table says outright that it is not (UMW b007, loc. 84).

## The ranked list

The rank follows the evidence that the idea makes money after costs. Only the first has any such evidence. The rest are ordered by how large the published gain is beside the likely cost of trading it, and then by whether later work disputes it. Platform work and data sit beside the rank as facts and did not change it.

**Table:** The eight new candidates, ranked

| Rank | Candidate | Best evidence | After costs? | Data in hand? |
| --- | --- | --- | --- | --- |
| 1 | Blank-check companies below cash value | A live fund that buys them. Two studies cover a neighbouring trade | Yes, the fund, in 2021 to 2023 | Partly, unchecked |
| 2 | Stocks on economic news days | Peer-reviewed, 1958 to 2009, and repeated to 2018 by authors who blame the choice of releases | Not measured, but the gap is several times the cost | Yes |
| 3 | Futures that hedgers just bought | Peer-reviewed, 1994 on | No | No |
| 4 | Friday's breakout held to Monday | Two books, and an old stock study | No | SPY only |
| 5 | Shorting stocks that small investors rush into | Peer-reviewed, 2018 to 2020 | No, and borrowing is dear | No |
| 6 | Betting against tiny cancer-drug companies | A count of 21 trials | No | Partly |
| 7 | Following insiders' purchases | Peer-reviewed to 2007 | Recent work finds nothing left | Yes |
| 8 | Stocks whose calls are dear against their puts | Peer-reviewed | Not measured, and later work blames borrowing fees | No |

### 1. Blank-check companies bought below cash value

A blank-check company, or SPAC, raises cash, parks it in a trust and looks for a business to merge with. Until a set day before the merger closes, a holder can hand the share back for its part of the trust. It first sells units, each made of one share and part of a warrant, which is a right to buy another share later. The two then trade apart.

**The rule.** Buy the share at or below its part of the trust. Sell when a deal announcement lifts the price, or get out before the last day to hand shares back. That is this page's version and not the book's. Jeffrey Neumann, the trader in the book, paid just over 10 dollars, about the usual cash value. He bought on a huge jump in volume, most often just before the close, which tended to come the day before a deal was announced. He sold on the announcement, or held until the ticker changed (UMW b132, loc. 5424). The book leaves out the size and what counts as a huge jump.

**Why it might pay, and who is on the other side.** The founders need shareholders' cash to win a deal, and give away part of the gain to get it. Buyers who chase the announcement pay the rest. Holders who stay through the merger lose heavily. The mean one-year return was −49.7 percent for 552 companies that merged from 2012 to 2023, in [Ritter's tables](https://site.warrington.ufl.edu/ritter/files/IPOs-SPACs.pdf). The redemption date also forces the price and the cash together, which is the condition Ed Thorp set for a safe trade of this kind (FF b169, p. 297).

**What is claimed.** Neumann says that for several months he often made 3 to 7 million dollars on one trade, and calls it a moment in time (UMW b132, loc. 5424).

**What is documented.** No study was found of the share bought alone below its cash value. The first two items below bought whole units at the offer price, warrants included, so they are evidence for a neighbouring trade and are likely to flatter this one. The third is the closest.

1. [Gahng, Ritter and Zhang](https://site.warrington.ufl.edu/ritter/files/SPACs.pdf) followed 458 companies listed from 2010 to 2020. Units bought at the offer and sold or redeemed five trading days before the end earned 23.9 percent a year on average. The median was only 5.6 percent, and none lost money. Buying at the first day's close gave 23.6 percent.
2. [A 2025 master's thesis](https://arno.uvt.nl/show.cgi?fid=188519) used the same method on 579 companies listed from 2021 to 2023. The average fell to 4.16 percent a year and the median to 2.69 percent, before trading costs.
3. [A live fund that buys them before the merger](https://sec.gov/Archives/edgar/data/1141819/000089418924000516/ck0001141819-20230930.htm) returned 4.64 percent a year from September 2021 to December 2023, after its 0.81 percent fee. Its worst quarter was −0.21 percent. [Treasury bills](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html) made about 3.2 percent a year over that span, by a rough sum of the yearly figures.

**Instruments, holding period and data.** US shares, held for weeks to two years. It needs daily prices that include names no longer traded, and the trust value and dates from filings, which are free at the SEC. The owner's Alpha Vantage key serves daily prices and a list of delisted names, but nobody has checked how many of these companies it covers.

**The worst loss.** With a working redemption it is what was paid above cash value. Without one there is no floor. Plan for a total loss on each company. The −49.7 percent above is an average over 552 of them, so many did worse.

**Cost to trade.** Spreads on these small shares were not found and have to be measured. Alpaca charges [100 dollars for each voluntary corporate action](https://docs.alpaca.markets/us/docs/voluntary-corporate-actions). Whether it accepts these redemptions is an [open question on its forum](https://forum.alpaca.markets/t/does-alpaca-allow-for-redeeming-spac-shares/6472). On a 10,000 dollar holding that fee is one percent, so a small account would sell in the market instead.

**Platform changes.** The platform would need a changing list of instruments, filing data, and handling for redemptions, splits of units and ticker changes.

**New?** Yes. The nearest earlier work is the closed-end fund discount and merger arbitrage, both in the [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md). Neither holds a share its owner can hand back for a set amount of cash by a set day.

**The strongest reason to expect failure.** The large returns came from the 2020 boom. Since then the median company has paid about what cash pays. [AQR](https://www.aqr.com/-/media/AQR/Documents/Insights/White-Papers/Are-SPACs-Still-Alive.pdf?sc_lang=en), which sells this trade, shows discounts above 10 percent a year only in the 2008 crisis.

### 2. Stocks on scheduled economic news days

**The rule.** Hold a broad stock fund from the close before a scheduled release to the close of that day, and Treasury bills otherwise. The releases are producer prices, the jobs report and Federal Reserve rate decisions. The book's version is shorter. The fund Medallion bought just before certain reports and sold almost at once (ZUCK b058, loc. 1768). The book names neither the reports nor the markets, and says the pattern did not hold for the government's jobs data.

**Why it might pay, and who is on the other side.** Floor traders cut their holdings before news and bought them back after. Medallion took the other side and called it insurance (ZUCK b059, loc. 1806).

**What is claimed.** The book gives no separate return for this trade.

**What is documented.**

1. [Savor and Wilson](https://faculty.wharton.upenn.edu/wp-content/uploads/2012/04/Draft20111128p_edited.pdf) found US stocks beat Treasury bills by 0.114 percent on an average news day from 1958 to 2009, against 0.011 percent on other days. There were 1,450 news days, about 28 a year. That works out to a Sharpe ratio near 0.61 before costs.
2. [Ernst, Gilbert and Hrdlicka](https://www.aeaweb.org/conference/2022/preliminary/paper/ktNibY2Y) found a similar ratio from 1990 to June 2018. They argue that much of the gap comes from which releases were picked. With all releases counted, news days look little better than other days. About half of the gain on news days came from Federal Reserve days, and only that half is statistically clear. For unemployment and inflation reports alone the gap was 0.063 percent, with a standard error of 0.044, so it could be zero.
3. [A 2023 survey](https://www.nber.org/papers/w31923) reports an average of about 0.16 percent a news day from January 2020 to August 2023. That figure was read second-hand.

**Instruments, holding period and data.** One stock index fund, held for one day about 28 times a year. The owner has SPY's daily prices, and the release dates are free.

**Cost to trade.** The edge is gone if a round trip costs 0.114 percent. At an assumed 0.02 percent, the Sharpe ratio is about 0.50.

**Platform changes.** The platform would need a calendar of releases. SPY is already captured.

**New?** Partly. The [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md) looked at the day before a Federal Reserve meeting, at 1.14 before costs, and set it aside because its years were already studied. The other releases were not looked at.

**The strongest reason to expect failure.** It may be ordinary pay for holding stocks, picked out by days that happened to do well.

### 3. Commodity futures that hedgers have just bought

Each Friday the US futures regulator reports who held what the Tuesday before. It separates hedgers, who trade the goods themselves, from speculators.

**The rule.** Rank about 26 commodity markets by the week's change in hedgers' net holding, as a share of all open contracts. Buy the fifth they bought most and sell the fifth they sold most. Enter at the next trading day's close after the report and hold for about 16 trading days.

**This is not the book's rule.** Jason Shapiro bets against speculators' extreme positions, and uses the level and never the weekly change (UMW b042, loc. 1497). He waits for a price reversal, sets the stop at that day's extreme, and leaves when positions return to normal (UMW b045, loc. 1629; UMW b046, loc. 1673). He will not disclose how his gauge is built. Published work supports the weekly change and leans against the level.

**Why it might pay, and who is on the other side.** Speculators chase a move and want to trade now. Hedgers take the other side and earn a small rebound.

**What is claimed.** Schwager reports 34.0 percent a year for Shapiro with a worst fall of 16.1 percent, after scaling the record to a set volatility (UMW b037, loc. 1272). The book does not say it was audited. When Shapiro ran the method by rule alone, his return for each unit of drawdown fell from between 3 and 4 to about 2 (UMW b047, loc. 1721).

**What is documented.**

1. [Kang, Rouwenhorst and Tang](https://conference.nber.org/conf_papers/f69870/f69870.pdf) tested 26 markets from 1994 to June 2012 in the draft read here. The gap between the top and bottom fifths was 0.667 percent over 20 days. Only 0.433 percent came after the report was public, at a score of 2.92. The paper was published in the *Journal of Finance* in 2020.
2. The same paper finds the opposite sign for lasting positions. Prices rise where hedgers stay short, which is the speculators' side. Shapiro's level rule leans against that.
3. [Maréchal](https://ideas.repec.org/a/wly/jfutmk/v43y2023i5p580-614.html) retested the idea on 1994 to 2017. The [slides on that work](https://business.ucdenver.edu/jpmorgancenter/content/marechal-2022) say it held up, and carry it on to 2020. Over 1994 to 2020 as a whole, hedgers' buying still comes before a higher return the next week, at a score of 2.49. That week starts on Tuesday, before the report is out, so part of the gain could not have been traded. Only the abstract and the slides were read.

**Instruments, holding period and data.** Commodity futures, held about three weeks. The position reports are free. The futures prices are not in hand.

**The worst loss.** Half the positions are short, and a short has no ceiling on its loss. A long can lose more than the contract's price, as crude oil showed when it settled below zero in April 2020. A margin call can force a sale before the rebound. The registration would use the platform's stress move, the larger of the worst one-session and two-session moves on record, with that month included. A position held for 16 days can lose more than that.

**Cost to trade.** The edge is gone if a full round trip costs 0.217 percent on each side. Neither paper's text read here nets out costs.

**Platform changes.** The platform would need futures, their monthly rolls and margin, and a broker that offers them. Alpaca does not.

**New?** Yes. The [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md) covers trend, carry, curve momentum and basis momentum in commodities. None of them uses who holds the contracts.

**The strongest reason to expect failure.** About a third of the published gain arrives before the report does, and the rest is small enough for trading costs to take it.

### 4. Friday's breakout, held to Monday

**The rule.** When a market closes on Friday at a new high, buy it and sell on Monday. When it closes at a new low, do the reverse. Peter Brandt credits the rule to Richard Donchian, whose move runs through Monday and into early Tuesday, and says he has never tested it (UMW b026, loc. 797). Medallion's version bought late on Friday in a clear upward trend and sold early on Monday (ZUCK b059, loc. 1806). Neither book says how long a high must stand, or what counts as a clear trend.

**Why it might pay, and who is on the other side.** Floor traders wanted to go home for the weekend holding nothing, and bought back afterwards (ZUCK b059, loc. 1806). Most trading has left the floors since, so that seller may be gone.

**What is claimed.** Medallion traded it, by the book's account. No separate return is given.

**What is documented.**

1. [Abraham and Ikenberry](https://ideas.repec.org/a/cup/jfinqa/v29y1994i02p263-277_00.html) found that after a falling Friday, US stocks fell on Monday nearly 80 percent of the time, by 0.61 percent on average. After a rising Friday they rose 0.11 percent. The effect was strongest in small and medium companies. Only the abstract was read.
2. [Fortune](https://www.bostonfed.org/-/media/Documents/Workingpapers/PDF/wp98_6.pdf) found that the average weekend loss in stocks had vanished after 1987. That is a related effect and not the same one.
3. No study of this rule on futures was found. [A 2020 paper](https://econpapers.repec.org/RePEc:wly:jfutmk:v:40:y:2020:i:3:p:479-500) compares Friday's return with the next Monday's in futures markets, which is a different pattern. Only its abstract was read.

**Instruments, holding period and data.** Liquid futures or index funds, held over one weekend. The owner has SPY.

**The worst loss.** No order can fill while markets are shut, so no stop limits the gap at the next open. A version that sells at Monday's close carries Monday's session as well. On a short or a future the loss can pass the money put up. The registration would use the platform's stress move, as in candidate 3.

**Cost to trade.** Up to 52 round trips a year in each market. The published gain after a rising Friday is 0.11 percent, which is small but above the cost of trading a large index fund.

**Platform changes.** For funds, little beyond a weekly schedule. For futures, the same as candidate 3.

**New?** Yes, though breakouts are not. No weekend rule was found in this repository or in quantitative-trading. The nearest work is the study of longer breakouts that test 3 describes, which showed no edge over entering at random. The overnight drift is also related, in the [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md).

**The strongest reason to expect failure.** The evidence is over 30 years old, and part of it may come from small stocks whose last Friday trade was already out of date.

### 5. Shorting stocks that small investors rush into

**The rule.** Short the stocks that small investors have bought most heavily that day, and hold for 20 days. How many stocks a day is left open here. The books do the opposite. Neumann bought names climbing the mention list of a stock forum (UMW b131, loc. 5385). The evidence supports the short side.

**Why it might pay, and who is on the other side.** Small investors buy what has caught their eye, and push the price too high for a while.

**What is claimed.** Neumann says many of those names rose five to ten times (UMW b131, loc. 5385).

**What is documented.** [Barber, Huang, Odean and Schwarz](https://profiles.wustl.edu/en/publications/attention-induced-trading-and-returns-evidence-from-robinhood-use/) found the top daily purchases at one app broker lost 4.7 percent over the next 20 days, and the most extreme about 9 percent. [Da, Engelberg and Gao](https://www3.nd.edu/~zda/Google.pdf) found that a rise in internet searches for a stock came before two weeks of higher prices, then a reversal within the year.

**Instruments, holding period and data.** US shares sold short, held for a month. The study's counts of holders came from the broker Robinhood and stopped in August 2020. No replacement is in hand.

**Cost to trade.** Borrowing. At 50 percent a year, 20 trading days cost about 4 percent and take nearly all of the 4.7. Popular stocks are the ones that get dear to borrow.

**Platform changes.** Hundreds of stocks, a borrow check and an attention feed.

**New?** Yes.

**The strongest reason to expect failure.** The gain and the borrowing fee peak in the same stocks, and a crowd can triple a price before it falls.

### 6. Betting against tiny cancer-drug companies before a trial result

**The rule.** Before a late-stage cancer trial reports, buy puts on a company worth under 300 million dollars. Michael Kean, the trader in the book, says no such company has ever passed (UMW b176, loc. 7259), and risks about 1 percent on a biotech trade, sometimes 2 or 3 (UMW b178, loc. 7361). The book does not say which put to buy, or when.

**Why it might pay, and who is on the other side.** Large drug makers look over every promising drug, so the ones left in tiny companies are the ones they passed over (UMW b176, loc. 7259). Hopeful holders are on the other side.

**What is documented.** A count by a reporter and a cancer doctor, [described here](https://www.fool.com/investing/general/2013/01/18/will-the-feuerstein-ratain-rule-hold-in.aspx), had such companies at 0 wins in 21 trials, against 21 in 27 for companies above 1 billion dollars. The original was not read.

**Instruments, holding period and data.** Puts, held for weeks. Trial dates are public. Nobody has checked for option prices on companies that later failed.

**Cost to trade.** Not known, and it decides the question. A put before a trial already costs a great deal, because everyone knows the result is coming.

**Platform changes.** Options orders, and a calendar of trial results.

**New?** Yes.

**The strongest reason to expect failure.** About two events a year cannot separate skill from luck, and the option seller has read the same count.

### 7. Following insiders' purchases

**The rule.** Buy after company officers report buying their own shares with their own money, and hold for about three months. The book sets no smallest purchase and no exit. It shows only that Neumann read the insider filings, and that they led him into a company later charged with fraud, which he sold in time (UMW b124, loc. 5070; UMW b125, loc. 5118). Skipping officers who buy at the same time every year is the first study's rule below.

**Why it might pay, and who is on the other side.** Officers know the business better than the shareholders who sell to them.

**What is documented.**

1. [Cohen, Malloy and Pomorski](https://www.nber.org/papers/w16454) found 0.82 percent a month from purchases and sales outside an insider's usual pattern, on 1986 to 2007 and before costs.
2. [A 2026 backtest of 38,435 purchases](https://antoniomarrazzo.substack.com/p/i-backtested-38000-insider-buys-heres), which is a blog post, found nothing left once shares had to be liquid and spreads realistic. The return beyond known factors was −1.4 percent a year, which is no different from zero.

**Instruments, holding period and data.** US shares, held about three months. Filings are free and the owner's key serves them.

**Cost to trade.** High, because the effect sits in small companies with wide spreads.

**Platform changes.** Hundreds of stocks and a filings feed.

**New?** Yes.

**The strongest reason to expect failure.** The most recent evidence says it has already failed after costs.

### 8. Stocks whose calls are dear against their puts

**The rule.** Buy stocks whose call options cost more than their puts imply, and sell those where puts cost more. How large the gap must be is not stated. *Advances in Financial Machine Learning* mentions the research in passing and gives no rule (AFML b194, loc. 7550).

**Why it might pay, and who is on the other side.** Informed traders may use options first.

**What is documented.** [Cremers and Weinbaum](https://www.econbiz.de/Record/deviations-from-put-call-parity-and-stock-return-predictability/10008498157) found about 0.50 percent a week, shrinking over their sample. [Later work](https://conference.nber.org/conf_papers/f184100/f184100.pdf) by Muravyev, Pearson and Pollet ties such signals to the fee for borrowing the stock. The first authors had checked a measure of that fee and reported that it did not explain their result, so the point is disputed. Both were read in summary.

**Instruments, holding period and data.** Hundreds of stocks and their options, held about a week. The owner's option prices cover few names.

**Cost to trade.** A weekly turnover of the whole portfolio, plus borrowing.

**Platform changes.** Large. It needs option data on every stock.

**New?** Yes.

**The strongest reason to expect failure.** The dear puts may mark stocks that are dear to borrow, in which case the fee takes the gain.

## What *The Misbehavior of Markets* added

Nothing it would be useful to test now. The book argues four things about prices.

1. Large moves come far more often than the bell curve allows.
2. Wild days come in clusters.
3. Prices have a long memory, so an old move still has a slight pull on today's.
4. Prices jump, so a trader cannot count on every price in between. That one bears on [how trades are filled](trading-practices-from-five-books.md#already-a-rule-on-the-platform) more than on what to trade.

It offers one model of them, called multifractal, that is meant to draw charts with the same wild days, clusters and jumps as real ones. On the currency prices it was fitted to, the pattern held for spans of two hours up to 180 days, and prices grew calmer over longer spans (MIS b117, loc. 3019). It gives no trading rule of its own with an entry, an exit and a size. It says the model cannot yet pick stocks or value options (MIS b021, loc. 489), that nobody trading on such ideas had reported great success (MIS b134, loc. 3518), and that hoping for serious gains is premature (MIS b136, loc. 3591). Its own position is that prices may not be predictable but risk can be judged (MIS b130, loc. 3405).

That was written in the early 2000s. So later studies were searched for any that turned one of these claims into a rule and counted what trading it costs.

The studies below are the closest ones found, not all of them. Two more use a gauge of memory to trade pairs of cryptocurrencies, and only their abstracts were read. [One from 2024](https://ideas.repec.org/a/gam/jmathe/v12y2024i18p2911-d1480990.html) reports profits and does not say whether costs are counted. [One from 2026](https://avesis.marmara.edu.tr/publication/details/09a0fe35-34ad-4a3f-83b5-cd6779ad7376/oai) reports gains for most of 2022 and 2023 after transaction costs of 0.01 percent.

### Holding less while prices are wild

Wild days cluster (MIS b106, loc. 2777), so a trader can cut back while they last (MIS b130, loc. 3405). Later work disagrees on whether that pays.

1. [Cederburg and others](https://www.lehigh.edu/~xuy219/research/COWY.pdf) tried it on 103 stock strategies, before costs, and 53 did better. On the whole US market it had a Sharpe ratio of 0.51 against 0.42 over the full history, a gap that could be luck. An investor who used only past data to decide how much of each version to hold got 0.42, against 0.46 for the plain market over the later years that test covers.
2. [Barroso and Detzel](https://econpapers.repec.org/RePEc:eee:jfinec:v:140:y:2021:i:3:p:744-767) found that costs generally removed the gain, by their abstract. The whole market was the exception. Its gain outlasted costs, but the resized version beat the plain one only when investors were optimistic.
3. [A 2024 paper](https://lbsresearch.london.edu/id/eprint/3716/) reports a gain after costs when many strategies are resized together.

**Why it is not on the list.** It could be traded with SPY, and no test of it on a stock index was found here or in quantitative-trading. But SPY's prices have already been read, so no unseen years are left to judge it on. As a way of limiting risk, it is under [Partly covered](trading-practices-from-five-books.md#partly-covered) on the companion page.

### Trading markets where past moves carry over

If prices have a long memory (MIS b017, loc. 370; MIS b106, loc. 2777), old moves should say something about the next one.

1. [Lo](https://www.nber.org/papers/w2984) found no long memory in US stock indexes once short-term effects were allowed for, by the abstract.
2. [Dias and Peters](https://link.springer.com/article/10.1007/s10614-019-09934-7) followed 21 country stock indexes from 2008 to 2017 and traded only where the direction of past moves had predicted the next one. At a cost of 0.20 percent a trade, their two monthly versions earned 7.63 and 9.87 percent a year against 3.87 for holding. The two weekly ones earned 5.53 and 6.94, and the two daily ones lost 26 and 32. Those figures are scaled so that each version swings as much as holding does. For the monthly versions that means a position about three times as large, and the study names no cost for the money that would take. Unscaled and before costs, they made 0.34 percent a month against 0.30. Every version on currencies lost money after costs.
3. [A test on Nasdaq stocks](https://www.wne.uw.edu.pl/download_file/784/494) used the book's own gauge of memory to choose pairs of stocks to trade against each other. It did not beat the index.
4. [A 2025 preprint](https://arxiv.org/pdf/2509.10483) forecasts the US stock market from 28 ordinary indicators, such as interest rates and moving averages. It reports that the forecasts work best in the months after a sharp change in how strongly prices show memory, and that they stay useful after a cost of 0.5 percent a trade. The level of memory alone did not help. A sharp change means the top or bottom 2.5 percent of months. The paper was not seen to say whether that cutoff used only prices known at the time. If it did not, no trader could have followed it.

**Why it is not on the list.** The gain on country indexes is close to trend following, which the [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md) covers. That study also traded at each index's closing level and not at the price of a future or a fund, and in small markets some closing prices may be old. The 2025 preprint's forecasts come from ordinary indicators. Memory only picks out which months to trust them in, by a cutoff that may have used later prices. The gains on cryptocurrencies rest on two abstracts and a very low cost.

### Trading on the multifractal model

The model forecasts how much prices will move. That is not a forecast of which way.

1. [Calvet and Fisher](https://econpapers.repec.org/paper/nbrnberwo/9839.htm) did better with it than with a standard model on currencies over 10 to 50 days, by their abstract.
2. [A later comparison](https://ideas.repec.org/p/zbw/ifwkwp/1737.html) on five stock indexes found that another model with a long memory, and no multifractals, gave the best forecast more often.
3. [One paper](https://arxiv.org/pdf/1806.07604) uses the idea to forecast Chinese stock returns a day ahead. [Another](https://ideas.repec.org/a/eee/phsmap/v438y2015icp223-235.html) picks US stocks with it and claims 6.12 percent a month, by its abstract. Neither was seen to count costs.

**Why it is not on the list.** No study was found that traded on the model and still gained after costs.

### Being paid for bearing crashes

Large moves are common (MIS b106, loc. 2777), and the extra return on stocks over Treasury bills may be pay for bearing them (MIS b122, loc. 3156).

1. The first half holds up. [A study of US stocks](https://arxiv.org/pdf/cond-mat/9803374) found large moves far more common than the bell curve allows, though less extreme than in the book's model of cotton prices.
2. On the second half, the nearest test compares stocks with each other. [Kelly and Jiang](https://www.nber.org/papers/w19375) found that the stocks most exposed to crash risk earned 5.4 percent a year more than the least exposed, after allowing for three common causes of return. That is by the abstract, which mentions no costs.

**Why it is not on the list.** It needs hundreds of stocks held long and short, and no repeat of it after costs was found.

### What it disputes in the other books

The book contradicts the others on two questions, whether past prices forecast and what chart patterns are worth. It also takes a side in two disagreements they already had, on stops and on spreading bets. The companion page sets all four out under [Where the books disagree](trading-practices-from-five-books.md#where-the-books-disagree).

## Ideas that are not new

These appear in the books, but earlier work already tested or priced the same idea. A changed setting on a failed rule does not make it new.

**Table:** The books' ideas that earlier work covers

| Idea and where it appears | What earlier work found |
| --- | --- |
| Buying recent losers and selling recent winners, by Thorp and Bamberger (FF b180, p. 315; FF b181, p. 317), Parker (UMW b164, loc. 6766), Medallion's rebound trade (ZUCK b099, loc. 3174) and Capital Fund Management (MIS b135, loc. 3555) | Entries 8, 10, 19, 44 and 50 of the [ranking](https://github.com/l3a0/quantitative-trading/blob/main/docs/candidate-ranking.md), and stock residuals in the [rule search](https://github.com/l3a0/quantitative-trading/blob/main/docs/rule-search.md). None passes |
| Buying on the day after good earnings, by Krejčí (UMW b184, loc. 7620) | Entries 12, 18, 46 and 47 trade the same day from open to close, and none passes. His verified record of 35.0 percent a year for 11.5 years (UMW b182, loc. 7520) rests partly on judgement of each stock. He later made a little over 10 percent a year (UMW b188, loc. 7823) |
| Fading a futures market's opening gap, by Laufer (ZUCK b044, loc. 1312) | Entry 40, on a European stock index |
| Trend following in futures, such as Ax's moving averages (ZUCK b042, loc. 1237) | The trend family of the rule search, and entries 33, 36 and 37 |
| Trend following on one market at a time. A 69-day average on the dollar against the yen claimed 7.97 percent a year (MIS b050, loc. 1350), and a rule that follows every 5 percent move claimed 36.8 percent a year with commission left out (MIS b124, loc. 3212) | The trend family of the rule search. The author of the second withdrew most of its profit in 1964, once he used prices a trader could have had (MIS b125, loc. 3246) |
| Buying the last six months' winners, cheap stocks and small companies (MIS b059, loc. 1555; MIS b060, loc. 1590) | The stock factors family of the rule search, at 0.88 after costs for value, momentum and profitability together. Nothing on company size alone was found there |
| Buying small companies for January (MIS b038, loc. 989; MIS b060, loc. 1590) | Already run in [quantitative-trading](https://github.com/l3a0/quantitative-trading), with a result the [ranking](https://github.com/l3a0/quantitative-trading/blob/main/docs/candidate-ranking.md) calls undecided. The book itself says that finding the effect seems to have killed it |
| Buying the target of an announced merger (WGF b066, loc. 1920) | The rule search has 0.57 after costs |
| Selling dear warrants against the stock, by Thorp (FF b083, p. 143) | The rule search covers selling calls hedged daily, at 1.0 before costs. On SPY, [an exploratory run here](explorations.md) of a covered call hedged that way had a t-statistic of 0.41 against holding the stock, before the hedge's trading cost |
| Buying futures just before the close after a late rise and selling at the next open, by Laufer (ZUCK b074, loc. 2299) | The overnight family of the rule search, at 1.1 after costs, set aside because its years are already studied |
| Selling index options because they look dear, by Long-Term Capital Management (WGF b078, loc. 2333; WGF b079, loc. 2362) | The same family of selling calls hedged daily. [This repository's runs](vol_premium.md) sold calls and puts. Exploratory runs with calls had a t-statistic of 2.25 on SPY when the hedge cost 0.005 percent, and no better than 1.88 on three other tickers. SPY's gain was gone at 0.05 percent. The registered test with puts found nothing, at 0.09 on SPY and 0.91 on IWM |
| Splitting money between a risky asset and cash and rebalancing, by Shannon | Entries 3 and 4 cover bet sizing and risk weighting. The book has a worked example and no market test |

## What was dropped, and why

**Table:** Ideas dropped without a test, by the reason

| Reason | Ideas |
| --- | --- |
| Rests on one person's judgement | Brandt's chart patterns, Shapiro's reading of commentators, Camillo's reading of social media, Kean's short sales of empty news, most macro trades, and taking a profit after news lifts a stock 40 percent in a week (MIS b124, loc. 3212) |
| The edge is not disclosed | Shapiro's gauge, and Medallion's other signals. The book names some, such as changes in analysts' forecasts, company filings and counts of news mentions, and gives no direction or holding time for them (ZUCK b108, loc. 3449). Also the currency funds of Richard Olsen, whose best and worst returned 21.05 and 3.15 percent in 2003, mainly because one borrowed more than the other (MIS b134, loc. 3518) |
| Too few separate periods to judge | Betting that three to eight good years are followed by bad ones (MIS b058, loc. 1529) |
| Needs speed | Trading headlines and central bank words by Sall, Bargh and Dhaliwal, and index futures against their stocks |
| Needs heavy borrowing | New against old Treasury bonds, swap spreads, and the European rate trades of Long-Term Capital Management. The firm's own bets were tied to one risk and fell together (WGF b112, loc. 3504) |
| Needs access | Convertible bonds against stock, five-year options, puts that technology companies sold to fund staff share plans (WGF b080, loc. 2397), mortgage securities, and shorting penny-stock frauds, whose shares are [hard to borrow](https://www.nber.org/papers/w24083) |
| Published evidence is against it | Stocks joining an index, where the gain fell from [about 7.5 percent in the 1990s to under 1 percent](https://alphaarchitect.com/2024/11/disappearing-index-effect/). Trading against the first reaction to news, when a price rises on good news and then falls (UMW b101, loc. 4105; UMW b198, loc. 8195). The books' examples were picked afterwards, and [a study of over 230,000 earnings reports](https://iro.uiowa.edu/esploro/outputs/journalArticle/Contrarian-Share-Price-Reactions-to-Earnings/9984962552002771) found little further drift after the price moved against the news, by its abstract. Crash insurance with puts (FF b219, p. 328), which [did worse than holding more cash](https://alphaarchitect.com/pathetic-protection/). Buying new highs in recent listings (UMW b166, loc. 6855), since recent listings [trailed companies of the same size](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) by about 3.6 points a year over five years. That table does not single out the ones at new highs |
| No date brings the prices together | Two listings of one company, and a holding company against its parts. Such gaps took [up to nearly nine years](https://www.wikipedia.com/wiki/Dual-listed) to close |
| Not a source of profit by itself | Switching a system off below its average (UMW b167, loc. 6904), leaving losers on Friday (UMW b033, loc. 1111), a three-day stop (UMW b025, loc. 741), and the labelling and sampling methods of *Advances in Financial Machine Learning*, which shows no profit after costs for any strategy |
| Illegal, or not a market | Inside information, fixed races, roulette and card counting |

## Figures in the books not to rely on

1. *When Genius Failed* and *The Man Who Solved the Market* report returns that their authors gathered. Neither says it audited them.
2. The gains on crash insurance quoted for Universa, 105 percent a year (FF b219, p. 328), probably count only the money spent on insurance. A whole portfolio would have earned far less.
3. Shapiro's record was rescaled by Schwager to a set volatility (UMW b037, loc. 1272), so it is not what an investor received.
4. *Advances in Financial Machine Learning* gives code in chapter 15 for the chance that a strategy fails. It passes a variance where a standard deviation belongs (AFML b148, loc. 5772), so copy the idea and not the code.
5. *The Misbehavior of Markets* gives the fall of 19 October 1987 as 29.2 percent (MIS b106, loc. 2777). The Dow [fell 22.6 percent](https://www.federalreservehistory.org/essays/stock-market-crash-of-1987).
6. The same book says 98 percent of a bell curve lies within three standard deviations, the usual unit of spread, of its middle (MIS b017, loc. 370). The figure is 99.7.
7. Its example of value at risk, a bank's estimate of its likely worst loss, turns a volatility of 10 percent into a 5 percent chance of losing more than 12 (MIS b142, loc. 3772). The bell curve gives about 16. The example may leave out a step, and the book's point does not depend on it.
8. It calls an average price change of 0.14 pfennig, the old German cent, twice the gap of 0.7 between the buying and selling price (MIS b117, loc. 3019). It is a fifth of it, so one of the figures is probably misprinted.
