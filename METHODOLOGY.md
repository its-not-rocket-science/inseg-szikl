# Methodology

Extended notes on data collection, processing, and interpretation.

---

## The emergence threshold

The rock emerges from the Danube when the Budapest Vigadó gauge reads approximately **92–93 centimetres**. This threshold was confirmed by direct observation between 2015 and 2018 by the Dunai Szigetek researcher, who observed the rock beginning to emerge consistently at this level.

The Dunai Szigetek analysis uses 92cm as the threshold for counting "starvation days." This is the figure used in this project.

---

## The Budapest Vigadó gauge

The gauge is located at 1646.5 river-kilometre, approximately 1.2km from the rock's location at 1645.3 fkm. The gauge has been in operation since 1876 and produces daily readings (historically taken at 7am or 8am).

### Zero-point shifts

The gauge reference point has changed three times:

| Period | Zero-point |
|--------|-----------|
| 1876–1943 | 95.98m BF (Baltic Sea datum) |
| 1944–2005(?) | 94.98m BF |
| Current | 94.97m BF |

The Dunai Szigetek analysis accounts for all three shifts by standardising against the Baltic datum. The specific date of the 1944→current transition is not definitively documented; the researcher used the hydroinfo.hu values throughout for consistency.

---

## Data reconstruction

The annual totals used in this project are based on:

1. **1876–2018:** Summary statistics from the Dunai Szigetek analysis (totals, averages, known peak years with exact day counts)
2. **Notable years with confirmed counts:** 1947 (62 days), 2003 (64 days), 2018 (73 days)
3. **Intermediate years:** Estimated from the reported statistics (average 1.8 days/yr pre-2003; average 16 days/yr 2003–2018; appearing in approximately 20% of pre-2003 years and 69% of 2003–2018 years)
4. **2019–2025:** Estimated from media reports and available gauge data
5. **2022:** ESA and media reporting confirms a significant low-water event
6. **2026:** Estimated at ~95 days based on the ~10cm water level reading (vs 33cm in 2018, which produced 73 days). The actual figure may be higher.

Intermediate pre-2003 annual values are approximations based on the reported statistics, not individual counts. The key statistical findings (1.8 vs 16 days/yr; 236 vs 257 total days; 20% vs 69% of years) are from the primary source and are accurate.

---

## The riverbed incision caveat

The Danube's physical riverbed between Budapest and the Serbian border has been measurably lowering since the early 20th century, primarily due to river regulation works and industrial dredging. This means that for a given discharge volume, the water surface is lower now than it was in 1876 — which will inflate the apparent trend in low-water days.

The Dunai Szigetek researcher acknowledges this explicitly and notes that the trend "cannot be attributed solely to climate change, river regulation, precipitation deficit, or bed-level lowering." However, the magnitude of the observed change (×8 frequency increase, summer appearance for the first time) is considered too large to be explained by physical channel changes alone.

This caveat should be noted when presenting the data. It does not invalidate the finding but does complicate straightforward attribution.

---

## What the data does and does not show

**What it shows:**
- A statistically significant increase in the frequency of low-water events at Budapest since 2003
- The first appearance of summer low-water events in the instrumental record
- A 2026 water level that is structurally different from any previous reading

**What it does not show:**
- Direct attribution to climate change vs other factors (though the ESA and European Drought Observatory provide attribution context)
- The cause of the pre-2003 appearances (some were winter ice events, which have a different physical mechanism)
- Precise figures for years without directly confirmed counts

---

## Suggestions for improvement

If you have access to the following, please open a GitHub Issue or pull request:

- Annual day counts from the official VIZEK.HU archive for 2005–2026
- Confirmed count for 2022 and 2026 from the Hungarian hydrological authority
- Clarification of the gauge zero-point transition date between 1944 and the current level
