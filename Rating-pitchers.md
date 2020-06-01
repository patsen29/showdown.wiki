## Step 1: Target stats
TODO: 2014 Kershaw as example?

## Step 2: Scale stats to 00/01 style
TODO: pitcher_scale_factor = 1.064/lgwOBA*.342

```
Generic 1B/2B/3B ratios are .778/.185/.037
wOBA = (0.7*bb + .991*(h-hr) + 2*hr) / bfp
```

## Step 3: Pick a control value
TODO: potential_ctrl = (out_per_400 - 224)/12 ?

## Step 4: Remove batter quota
TODO: baseline batter chart: OB 8.0, 4.02 out, 1.17 so, 4.35 bb, 7.23 1b, 1.86 2b, 0.39 3b, 2.15 hr (.840 wOBA)

## Step 5: Pick chart
TODO

- Give HR 20 to pitchers with ~1.55 HR or more?
- Tricky way to assign 2B: `((0.29045*(hit_per_400 - hr_per_400) + 2*hr_per_400) / (20-bAdv) - 2*HR_on_chart) / 1.25`
  - Estimates pitcher ISO, removes batter quota and HR contribution, sends rest to 2B
- Assign 1B: `(20*chart_wOBA - 0.7*chart_BB - 1.25*chart_2B - 2.0*chart_HR) / 0.9`, and then round.
- If rounding is bad, try different control.
- Outs should be between 14-17. Chart wOBA shouldn't be less than .105, and over .300 should be super rare (Dotel, Brantley)

## Step 6: Pitcher role and stamina
- Check raw IP/G to determine role. Anyone over 3.5 should be a starter, anyone under 2.5 should be a reliever, rest could go either way?
- If Sv/G > 0.27, give them closer role (gets a bit muddy near the boundary, but not that much)
- For IP rating, calculate `IP/(G+5*GS)` factor. Multiply by 6 if a starter, and round to the nearest whole number. This accounts for swingmen.
  - For openers/bulk men, this logic breaks. Assign Starter/Reliever role by raw IP/G, and then use that as IP rating as a guide. Might need to look at max pitcher per game as a guide for long men too (max pitches/game / 16 for innings).

## Possible improvements
TODO