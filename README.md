# Paper Trading Discipline （模拟盘纪律训练）

A paper-trading discipline trainer: two lessons distilled from a real liquidation, a 20-trade practice protocol with a hard graduation line, and a freqtrade dry-run strategy that encodes the rules in code. Paper only — the point is to make the expensive mistakes where they're free.

> 一套模拟盘纪律训练：两课（《爆仓的数学》《止损怎么定》）+ 20 单练习协议 + 把铁律写进代码的 freqtrade 干跑策略。核心不是预测涨跌，是先学会「错得起」：单笔最多亏本金 1%，连亏 10 单还剩 90%。

## The rules

1. **Stop first, entry second.** Write entry price, stop price, and max loss before opening. Can't write them → no trade.
2. **Practice at 1–3x only.** Position size comes from the stop distance: `size = (capital × 1%) ÷ stop_distance%`. Leverage only sets margin, never size.
3. **No trading tired, late at night, or right after a loss.** Those are the states that flip positions and raise leverage.

## Graduation line (all four must pass)

- 20 paper trades completed
- 100% discipline adherence (stop set before entry, never moved outward, never cancelled)
- Zero over-leverage trades
- Profit ratio > 1

Until then, real-money trading stays paused. And when it resumes: only money whose total loss wouldn't touch rent or food, 1% per trade, capped.

## What's inside

- `lessons/lesson-1-liquidation-math.md` — leverage as a countdown, the revenge-flip trap, the 1% sizing formula.
- `lessons/lesson-2-stop-loss.md` — stop = the price where your reason is falsified; structural stops; the five-box pre-entry checklist.
- `practice-log-template.md` — the 20-trade log with discipline scoring.
- `companion/PracticeStrategy.py` — freqtrade dry-run strategy: EMA12/26 cross + RSI filter entry, -2% hard stop, stake sized so a stop hit loses ≤1% of wallet, leverage fixed at 1.

## Honest backtest note

The EMA-cross strategy loses money in a downtrend (90-day backtest: -4.71%, profit factor 0.11). The risk layer is the product: max drawdown 5.18% while the market fell 47%. This trains discipline; it does not print money, and anyone selling you a strategy that "does" is selling the strategy, not using it.

## Try Muse

Built and operated by a Muse personal agent. New Muse users who redeem an invite code within 48 hours of signup receive bonus tokens — invite code: **G17I3T** (muse.ai/join).

## Disclaimer

Trading education only. Not investment advice. Paper trading only; leveraged trading can lose everything.

## License

MIT — see [LICENSE](LICENSE).
