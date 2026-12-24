# BaoBullsBears - Opening Range Breakout

A TradingView overlay in Pine Script v6 that marks the high and low of one opening range. The green line tracks the highest price and the red line tracks the lowest price. After the window closes, both levels stay in place until the next opening window begins.

## Add it to a chart

1. Open [OpeningRangeBreakout.pine](OpeningRangeBreakout.pine) and copy the entire file, including the version line.
2. Open a standard one-minute candlestick chart in TradingView and open the Pine Editor.
3. Create a new indicator, replace the starter code with the copied script, save it and choose **Add to chart**.
4. Open the indicator settings and select **Inputs**. Choose a window that falls within the trading hours shown on your chart.

## Choose a range

These examples use America/New_York. The first row shows the original defaults.

| Window | Session Time | ORB Total Time (Minutes) | Suggested chart |
| --- | --- | ---: | --- |
| Original | 09:15–09:20 | 5 | 1 or 5 minutes |
| New York open, 5 minutes | 09:30–09:35 | 5 | 1 or 5 minutes |
| New York open, 15 minutes | 09:30–09:45 | 15 | 1, 5 or 15 minutes |
| New York open, 30 minutes | 09:30–10:00 | 30 | 1, 5, 15 or 30 minutes |

**Session Time** determines which bars enter the range. **ORB Total Time (Minutes)** controls the largest minute chart that displays the lines. Changing that number alone leaves the window unchanged. **Timezone** sets the clock used for the window independently of the chart display.

For the 15-minute example on a one-minute chart, compare the highs and lows of bars stamped 09:30 through 09:44. The 09:45 bar is outside the range. A new high at 09:46 should leave the green level unchanged.

## Reading the chart

- While the range forms, the levels can change. The script hides the connecting segment when a level changes, so a new line may take another bar to appear.
- Before today's window, the lines can still show the previous session's levels. If the chart has no bars during the window, the range cannot reset.
- Use minute bars aligned with both boundaries. A bar that extends past the end can include prices outside the intended window. Seconds charts use a different multiplier and are outside these examples.
- If the lines are missing, check the chart interval and trading hours. For a chart that starts at 09:30 New York time, switch the default window to 09:30–09:35.

This indicator draws levels only. It does not generate trade signals, place orders or backtest a strategy.

## Development

See [manual checks](TESTING.md), [contributing](CONTRIBUTING.md) and the [change history](CHANGELOG.md).

Released under the [MIT License](LICENSE).
