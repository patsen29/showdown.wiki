# Rating hitter charts

## Step 1: Target stats
Take the player's stats, and scale to 400 PA. To keep it simple, I only look at AB, H, 2B, 3B, HR, BB, SO, and call PA = AB + BB. 

Optionally, you might want to add HBP to the BB, and remove IBB from both BB and PA.

Example: 2012 Trout 
- He has 559 AB, 182 H, 27 2B, 8 3B, 30 HR, 67 BB, 139 SO, 49 SB. 
- Effective PA is 626×(559+67), so we divide his stats by 626 and multiply by 400.
- Per 400 ratios: 116.3 H (182/626×400), 17.3 2B, 5.1 3B, 19.2 HR, 42.8 BB, 31.3 SB (.413 wOBA)

## Step 2: Scale stats to fit 00/01 style
To best match the 00/01 set, we need to take those per_400 stats, and scale them to the expected result we want in that set. The scale factor includes a constant, and relies on the league average wOBA. I use a lookup table by year to grab the right number.

Once we have that scaling factor, we can apply it to the per_400 stats. 

`scale_factor = .947 / lgwOBA × .342`

I apply it to BB/H/2B/3B/HR. Then we find the new outs rate, and scale out types to that. Steals, I leave as is.

Example: Trout from above
- Per 400 stats: 116.3 H, 17.3 2B, 5.1 3B, 19.2 HR, 42.8 BB, 31.3 SB
- scale_factor for 2012 = .947 / .317 × .342 = 1.022
- Hits: 116.3 × 1.022 = 118.9
- That makes 17.7 2B, 5.2 3B, 19.6 HR, and 43.7 BB
- 1B: 118.9 - 17.7 - 5.2 - 19.6 = 76.4
- SB remains the same, at 31.3
- Outs: 400 - Hits - BB = 400 - 118.9 - 43.7 = 237.4
- SO: adjusted_out × base_SO / (base_AB - base_H) = 237.4 × 139 / (559-182) = 87.5
- Adjusted wOBA: (0.7×BB + 0.9×1B + 1.25×2B + 1.6×3B + 2×HR) / 400 = .423

## Step 3: Pick an On Base value
Batters are much more constraints in which OB values lead to valid charts. Still, we start by picking one, and we can try a different one later.

`potential_ob = (320 - out_per_400)/12 + 3.4`

Example:
- Trout has 237.4 outs, so potential_ob = (320 - 237.4)/12 + 3.4 = 10.3
- This means OB 10 or 11 are good starting points. We'll use 10 for this example.

## Step 4: Remove pitcher quota


TODO: baseline pitcher chart = +3.4 ctrl, 16.02 out, 4.32 out, 1.14 bb, 2.01 1b, 0.74 2b, 0.00 3b, 0.09 hr (.186 wOBA)

`chart_1B+ = (0.43 × sb_per_400) / bAdv`


## Step 5: Pick chart
TODO: Out 2-6 (6 in 01 only), chart wOBA shouldn't be higher than 1.050, or lower than .640 (Rickey .585). Maybe steals make it better? Not including 1B+ in wOBA yet.

## Step 6: Speed
|SB per 400|Speed|
|:--------:|:---:|
|9.3 and up|  A  |
|1.3 to 9.2|  B  |
|0 to 1.2  |  C  |

### Advanced speed
To use full 8-24 speed, you can use the following system:

* Use spF = (3×3B + SB) / PA × 400 as a speed factor
* If spF > 18.8, then speed A: 14.8 + .16(spF)
* If spF > 5.2, then speed B: 10.8 + .37(spF)
* Otherwise, speed C: 9.8+.51(spF), with some zero's dropping to 9.


## Step 7: Defense
It took about 25 games at a position to qualify in 01. That might be too strict?

TODO: Convert RAA/position modifier to Showdown scale

## Possible improvements
- The scaling multiplier might be replaced with a different baseline control (and/or pitcher chart). This might also help with super low OB charts.
- SO might need to be scaled by year, to make sure we don't cap everyone. Need to check GB too.
- Speed: look at alternatives beyond SB/400. See if speed scores match better, and try a numeric chart too. Also look at sprint speed for current seasons.
- Defense still going by old theory, check standard deviation of 01 set by position. Prefer savant RAA for current. Find best catcher metrics.