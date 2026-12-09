---
layout: post
title: Same weather circulations but hotter days
date: 2026-11-24
description: A plain-language note on how the same weather pattern brings more heat today
tags: weather heatwaves climate-change
categories: weather
---
When a heatwave hits, two questions come up. Was the weather pattern unusual? And would the same
pattern have been this hot 40 years ago? The first is about the **circulation** of the atmosphere
(dynamics). The second is about the **heat** the air carries, which rises as the climate warms
(thermodynamics). Separating the two is the idea behind the storyline approach to climate change
(Shepherd et al., 2018): take the weather pattern as given, and ask what warming has changed.

One way to do this is with **analogues**. An analogue is a past day whose large-scale circulation
looks very similar to a chosen pattern. The idea goes back to Lorenz (1969). If we compare days with
the *same* circulation from different decades, the difference in their temperature comes from the
changed climate, not from a different weather pattern. This "flow analogue" method has been
developed at IPSL by Pascal Yiou, Davide Faranda and colleagues (Faranda et al., 2024;
Noyelle et al., 2025).

I tried a simple version for **Austria** and **France**, with ERA5 summers (June to August). I took
the typical blocking pattern over each region, found the 100 days with the closest circulation in
1979–2001 and the 100 closest in 2002–2024, and compared their temperatures.

<div class="row justify-content-center">
  <div class="col-sm-12 mt-3">
    {% include figure.liquid path="assets/img/flow_analogue_2regions.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    <div class="caption">Left: the blocking circulation over each region (500 hPa geopotential height
    anomaly), almost identical in both periods. Right: temperature on these days, 1979–2001 (blue)
    and 2002–2024 (red).</div>
  </div>
</div>

The circulation is almost the same in both periods (pattern correlation 0.98 for Austria and 0.96
for France). Yet the days under it are now about **1.7 K warmer in Austria and 1.5 K warmer in
France**. The same blocking now brings hotter days.

This is a simple illustration, not a formal attribution study. It compares two historical periods,
so the warming includes both human influence and natural variability, and the result depends a
little on how the analogues are chosen.

The circulation decides *where and when* the heat happens. The warming climate decides *how hot*
it gets.

**References:**
Faranda et al. (2024), [ClimaMeter, *Weather Clim. Dyn.*](https://doi.org/10.5194/wcd-5-959-2024) ·
Lorenz (1969), *J. Atmos. Sci.* ·
Noyelle et al. (2025), [*Weather Clim. Dyn.*](https://doi.org/10.5194/wcd-6-817-2025) ·
Shepherd et al. (2018), [*Climatic Change*](https://doi.org/10.1007/s10584-018-2317-9)
