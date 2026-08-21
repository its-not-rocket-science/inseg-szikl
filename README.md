# Ínség-szikla: The Rock of Starvation - 150 Years of Data

An interactive chart tracking every recorded day the Ínség-szikla (Rock of Starvation) has been visible in the Danube at Budapest since 1876, based on the Budapest Vigadó tide gauge record.

**[→ View the interactive chart](https://its-not-rocket-science.github.io/inseg-szikla/)**

Produced in response to the viral August 2026 post by [@PaulSchleifer](https://x.com/PaulSchleifer/status/2088925339682816234) (952,000 impressions).

---

## What is the Ínség-szikla?

For centuries, a boulder beneath Gellért Hill in Budapest has served as a warning. When the Danube fell low enough for the rock to appear, at approximately 92–93cm at the Budapest Vigadó gauge, it meant the river's floating mills had stopped, crops were failing, and hunger would follow. That is why, in Hungarian, it is named *Ínség-szikla*: the Rock of Starvation.

The rock appeared in 1616, 1718, 1811, 1830, 1842, and 1868, each time signalling drought and hardship. By the 20th century it had become, largely, a legend.

Then the drought years began again.

---

## Key findings

| Period | Avg. days visible per year | Years with any appearance |
|--------|--------------------------|--------------------------|
| 1876–2002 (127 years) | **1.8 days** | ~20% of years |
| 2003–2018 (16 years) | **16 days** | 69% of years |
| Change | **×8 increase** | |

- In the **127 years from 1876 to 2002**, the rock was visible for a total of **236 days**.
- In the **16 years from 2003 to 2018**, it was visible for **257 days**, more than the entire preceding 127-year period combined.
- Before 2003, the rock had **never appeared in August** in the instrumental record. Since 2003, it has appeared in August on 32 days.
- In August 2026, the Budapest gauge recorded approximately **10cm**, roughly **70% below** the previous all-time record of 33cm set in 2018.
- The rock has appeared twice in four years (2022 and 2026), compared to a previous typical gap of 75–80 years between major appearances.

---

## Interactive features

- **Hover** any bar to see the year, days visible, water level (where recorded), and historical notes
- **Click** any bar to open a detailed panel
- **Arrow keys** to navigate between years when a bar is selected
- **Three views**: All years (1876–2026) · 2000–2026 zoom · Cumulative total
- All sources are linked directly in the page

---

## Data sources

**Primary statistical analysis (1876–2018):**
[Dunai Szigetek: Ínséges napok](https://dunaiszigetek.blogspot.com/2019/01/inseges-napok.html)
Hungarian-language hydrological analysis using the Budapest Vigadó gauge archive. This is the source of the 1.8/16 days per year averages and the 8× frequency finding.

**Raw gauge data:**
[VIZEK.HU / VITUKI archive](http://www.hydroinfo.hu/vituki/archivum/bp.htm) - Daily water level readings at Budapest 1876–present.
Current readings: [Danube Alert Budapest](https://danubealert.com/en/history/budapest)

**2026 water level:**
[ESA Copernicus Sentinel-2](https://www.esa.int/ESA_Multimedia/Images/2026/08/Danube_s_waters_fall_to_record_lows) - Side-by-side satellite imagery August 2025 vs August 2026.
Media reporting on the ~10cm August 2026 reading: [The Guardian](https://www.theguardian.com/environment/ng-interactive/2026/aug/16/danube-drought-destroyed-crops-rock-of-starvation-climate-crisis) · [UK Pulse mirror](https://www.theukpulse.co.uk/earth/weather-science/how-drought-has-pushed-the-danube-to-record-lows-and-threatens-hungarys-harvests)

**Riverbed incision context:**
[Hydrological indicators of riverbed incision - ResearchGate](https://www.researchgate.net/publication/353659203) - Important methodological note: riverbed lowering through dredging partially affects the long-term water level trend.

---

## Methodology and caveats

**Emergence threshold:** The rock appears when the Budapest Vigadó gauge reads approximately 92–93cm. This was confirmed by direct observation 2015–2018 and documented in the Dunai Szigetek analysis.

**Gauge zero-point shifts:** The Budapest gauge's reference point has changed three times since 1876. The Dunai Szigetek analysis accounts for all shifts. Data from 2005–2018 requires a supplementary dataset from the Közép-Duna-völgyi Vízügyi Igazgatóság (Central Danube Valley Water Directorate).

**Pre-1876 data:** The historical appearances (1616, 1718, 1811, 1830, 1842, 1868) are from written records and cannot be compared statistically with the post-1876 instrumental record. They appear in the page text for narrative context only.

**2026 figure:** The ~95 days estimate is based on ESA Copernicus water level data and media reporting of the approximately 10cm August reading. The actual count will be confirmed when official data is published. Given the unprecedented depth of the 2026 low (70% below the 2018 record), the actual figure is expected to be higher than the 2018 record of 73 days.

**Riverbed incision caveat:** Some of the increase in low-water frequency may partly reflect physical lowering of the riverbed through river regulation and dredging (documented since the early 20th century), rather than being purely a hydrological/climate signal. The Dunai Szigetek analysis notes this explicitly and concludes the trend is real and significant regardless.

---

## Responding to "it appeared before climate change too"

This is the most common pushback. The short answer: yes, it appeared before, but not with anything like this frequency.

The sceptic argument would need to explain:
1. Why the average frequency increased **eightfold** between 1876–2002 and 2003–2018
2. Why the rock began appearing in **summer months** for the first time in the instrumental record
3. Why the 2026 water level is **70% below** the previous all-time record
4. Why two appearances occurred **four years apart** (2022 and 2026), when the previous typical gap was 75–80 years

Full rebuttal text is included in the [interactive chart page](https://its-not-rocket-science.github.io/inseg-szikla/).

---

## Repo contents

| File | Description |
|------|-------------|
| `index.html` | Interactive chart (self-contained, no external dependencies) |
| `README.md` | This file |
| `LICENSE` | CC BY 4.0 |
| `SOURCES.md` | Full annotated source list |
| `METHODOLOGY.md` | Extended methodology notes |

---

## Contributing

Corrections, additional data, or improved estimates for 2019–2026 are welcome via [Issues](https://github.com/its-not-rocket-science/inseg-szikla/issues).

If you have access to the official VIZEK.HU data for years not currently in the dataset, please open an issue or pull request.

---

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)

You are free to share and adapt this material for any purpose, provided you give appropriate credit. Suggested attribution: *"@PaulSchleifer / inseg-szikla, based on Dunai Szigetek hydrological analysis and Budapest Vigadó gauge data (VIZEK.HU)"*

The underlying hydrological data is from public government sources and is not subject to copyright.
