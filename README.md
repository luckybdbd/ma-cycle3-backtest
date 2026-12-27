# 5破10推演量化策略 Dashboard

Static research dashboard for the A-share 5/10 projection quant strategy.

Signal: cycle-3 first appearance, projected next-day 5/10 cross, projected
5/10 gap expansion of at least 1 percentage point, an at-least-1% breakout
above the prior two daily highs, group breadth of at least 10%, and a composite
score of at least 0. The score is used for global ranking and position sizing.
Breadth quality filter: if group diffusion rises by at least 30 percentage points while group
many ratio rises by no more than 5 percentage points, that group is skipped that day.

Exit: AI hardware is cleared at the close when the Shanghai Composite enters
MA5-to-MA10 bearish transition. A stock with more than 8% holding return sells
half on the first lower high and clears the remainder after the prescribed
lower-high sequence. A holding group is cleared at the close when its breadth
first declines after having reached 90%. Tiered MA5 exits apply at the close:
below 3% profit exits below MA5, 3%-15% profit exits below MA5×1.03, and
above 15% profit exits below MA5×1.02. If cumulative MAE makes a new low for
two consecutive trading days, the position exits at that day's close. A -8% stop is enforced
intraday from the next trading day. If MFE remains below 2% after the second
trading day, the position exits at that close.

When group breadth first reaches 40%, the up-down-up rule exits at the close of the second up day after the first group many ratio
reading at or above 40% forms an up-down-up pattern. The first qualifying day
is the only anchor.

Portfolio overlay: AI-hardware exposure follows the Shanghai Composite
MA5/MA10 stage. Global score fill is enabled, group name and per-group caps are
removed, and each stock is capped at 30% while total exposure remains capped.
Score weights are 40% group many ratio, 40% projected 5/10 gap, and 20% volume ratio.

The site is generated from local research output. It is a backtest visualization,
not investment advice or a live trading system.
