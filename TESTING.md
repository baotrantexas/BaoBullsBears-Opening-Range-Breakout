# Manual checks in TradingView

Use standard candlesticks on a day with complete data. Record the symbol, date, chart interval, session hours and indicator inputs with any failure.

| Check | Procedure | Expected result |
| --- | --- | --- |
| Load | Add the script to a one-minute chart with bars from 09:15 New York time. | The editor accepts the script. Default inputs show 09:15–09:20 and 5. |
| Range | Set 09:30–09:45 and 15. Compare the 15 one-minute candles starting at 09:30 with the lines after 09:45. | Green equals the maximum high and red equals the minimum low. |
| Boundary | Find a day where the 09:45 candle exceeds either extreme. | Both levels retain their pre-09:45 values. |
| Visibility | Keep the window fixed and switch to a 15-minute chart. Change the minutes setting from 15 to 5, then back. | Both lines disappear and return. |
| Clock | Change only the chart display timezone from New York to Chicago. | The same bars determine the levels. The 09:30 New York start displays as 08:30 Chicago. |
| Reset | Replay across two days with different ranges. | Previous levels persist until the first bar of the next window. The new range uses only the new window. |

These are reproducible checks for a reviewer to run, not recorded test results.
