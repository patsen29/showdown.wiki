# MLB Showdown Card Creation Wiki

## wOBA
Most of my material uses wOBA as a single metric to find the strength of a hitting line. The intention is to weigh baseball events in a simple linear way to estimate runs, better than OPS or other metrics.

`wOBA = (0.7×BB + 0.9×1B + 1.25×2B + 1.6×3B + 2.0×HR) / PA`

Alternatively, instead of calculating 1B, we can use hits, and write the formula as follows:

`wOBA = (0.7×BB + 0.9×H + 0.35×2B + 0.7×3B + 1.1×HR) / PA`

For pitchers, we typically don't have 1B/2B/3B splits. So I use H-HR, and assume average splits. Given how loose the doubles are on their chart, this is fine.

`wOBA_pitching = (0.7*BB + 0.991*(H-HR) + 2.0*HR) / BFP`

## Advantage and baseline

Every batter and pitcher has a chart with 20 results, and Ctrl/OB makes a sliding scale of batter/pitcher advantage which also has 20 results. So all my math is scaled to 400 results, to represent every dice combination.

If a hitter has OB 9, and faces a pitcher with Control 5, then rolls of 1-4 will be batter advantage, and 5-20 will be pitcher advantage. Since the batter gets advantage 4 times out of 20, and this is just the difference between OB and Ctrl, we can write this as:

`bAdv = OB - Ctrl`

Consequently, pitcher advantage is (20-Adv), so it helps to keep bAdv as a key part of the formula.

## Player matchups

Whenever two players match up, the 400 resulting combinations can be shown as a function of advantage, and each player's charts.

`Result_per_400 = bAdv*bChart + pAdv*pChart`

So if a hitter with OB 8 and 18-20 HR, faces off against a pitcher with Ctrl +4, and no HR,

```
bAdv = OB - Ctrl = 8 - 4 = 4

HR_per_400 = bAdv*bChart + pAdv*pChart
HR_per_400 = 4*3 + (20-4)*0 = 12
```

So this hitter would be expected to hit 12 HR every 400 PA against this pitcher.

## Rating hitters
[Rating hitters](https://github.com/patsen29/showdown/wiki/Rating-hitters)

## Rating pitchers
[Rating pitchers](https://github.com/patsen29/showdown/wiki/Rating-pitchers)

## Assigning points
[Assigning points](https://github.com/patsen29/showdown/wiki/Assigning-points)