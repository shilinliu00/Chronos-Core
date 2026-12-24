# Chronos-Core: High-Precision Temporal Feature Extraction Engine

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)]()
[![Python](https://img.shields.io/badge/python-3.9%2B-blue)]()
[![Coverage](https://img.shields.io/badge/coverage-100%25-success)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

A high-performance Python library that converts linear Gregorian timestamps (UTC) into 4-dimensional cyclic coordinates (Base-60) using strict astronomical physics. Built for feature engineering in non-linear periodic time-series modeling.

---

## 🛑 The Problem: Why not just use `datetime`?

Standard `datetime` libraries assume a linear progression of time and rely on administrative approximations (e.g., Jan 1st boundaries, 28/30/31-day months, leap years). However, natural phenomena, human behavioral cycles, and certain financial market rhythms (like agricultural futures or seasonal macro-trends) do not adhere to administrative calendars. They adhere to **solar and orbital mechanics**.

**Chronos-Core** solves this by bridging astronomical ephemeris algorithms with abstract algebra, mapping raw UTC timestamps into a continuous, physics-corrected cyclic group ($\mathbb{Z}_{60}$).

---

## 🚀 Core Architecture & Engineering Highlights

### 1. Astronomical Physics Kernel
Chronos-Core calculates absolute Earth-Sun orbital mechanics to define strict temporal boundaries:
* **Equation of Time (EoT):** Corrects the discrepancy between Mean Solar Time (clock) and Apparent Solar Time (sundial) caused by Earth's orbital eccentricity. Essential for sub-hour precision during temporal boundary transitions. It is evaluated at the fractional day of year (`calculate_equation_of_time_at`), so the correction drifts smoothly through the day instead of stepping at midnight.
* **Solar Ecliptic Longitude ($\lambda$):** Computes exact solar positioning relative to the J2000.0 epoch. The annual cycle strictly resets at $\lambda = 315^\circ$ (LiChun, Start of Spring), dynamically resolving the "Year Boundary" edge cases.
* **Solar Declination ($\delta$):** Derives the Sun's celestial latitude from $\lambda$ via $\delta = \arcsin(\sin\varepsilon \cdot \sin\lambda)$, with the J2000 mean obliquity $\varepsilon = 23.4393^\circ$. Available as `calculate_solar_declination` for seasonal boundary diagnostics; it takes an optional precomputed longitude, so callers that already have $\lambda$ skip recomputing it.
* **Next solar term:** `next_solar_term(dt)` bisects solar longitude to find the moment (aware UTC) and name of the next 24 solar term boundary, good to roughly a minute; a moment exactly on a boundary returns the following term.
* **Previous solar term:** `previous_solar_term(dt)` is the mirror image, bisecting backward to find the moment (aware UTC) and name of the term boundary at or before a moment, good to roughly a minute; a moment exactly on a boundary returns that boundary's term, and the returned moment sits just before the boundary so chaining calls walks the table backward.
* **Term lists:** `next_solar_terms(dt, count)` lists the next `count` term boundaries after a moment, earliest first; `previous_solar_terms(dt, count)` lists the `count` boundaries at or before a moment, most recent first. Both chain the single term lookups, including the DaHan to LiChun wrap, so a full year of terms is one call.
* **Named solar term:** `next_solar_term_named(dt, "DongZhi")` finds the next winter solstice after a moment, and `previous_solar_term_named(dt, term)` is the mirror image, returning the most recent occurrence at or before a moment. Names take the English term (case insensitive) or the Chinese term (e.g. "冬至"), so the next LiChun year boundary is one call away.
* **Named term lists:** `next_solar_terms_named(dt, "DongZhi", 3)` lists the next three winter solstices, about a year apart, and `previous_solar_terms_named(dt, term, count)` is the mirror image, most recent first. Both chain the single named lookups, so a moment exactly on the boundary starts the next list at next year's occurrence and ends the previous list at that occurrence.

### 2. $\mathbb{Z}_{60}$ Modular Arithmetic Engine
Temporal coordinates are modeled within a finite cyclic group $\mathbb{Z}_{60}$.
* **Memory Optimized:** Core objects utilize Python's `__slots__` to eliminate dictionary overhead, enabling the generation of millions of temporal data points with a minimal RAM footprint.
* **O(1) Pattern Matching:** Relationships between time points are computed via modular arithmetic rather than heavy lookup tables. For example, a 180-degree phase shift (Clash) is evaluated as:
  $$(a - b) \pmod{12} = 6$$
* **Hashable States:** Objects implement `__hash__` and `__eq__`, allowing temporal states to be directly used as keys in Hash Maps for high-speed frequency counting.
* **Closed-form stem–branch resolution:** `CyclicVariable.from_stem_branch(stem, branch)` solves the Z_10 × Z_12 index via the Chinese Remainder Theorem in O(1), replacing the old O(60) brute-force search.
* **Chinese label parsing:** `CyclicVariable.from_label_cn(label)` is the inverse of `str()`, turning a two character pillar label such as 甲子 back into its cycle index, and rejecting unknown characters and parity mismatched pairs. Surrounding whitespace is ignored.
* **Pinyin label parsing:** `CyclicVariable.from_label_en(label)` is the inverse of `stem + branch`, turning a pinyin pillar label such as JiaZi back into its cycle index, and rejecting unknown stems, unknown branches, and parity mismatched pairs. Matching is case insensitive, so `jiazi` and `JIAZI` parse the same way, and surrounding whitespace is ignored. One space or hyphen may sit between stem and branch, so `Jia-Zi` and `Jia Zi` parse the same as `JiaZi`.
* **Ten Gods (十神) layer:** `CyclicVariable.ten_god(other)` judges the classic ten-god relation between two stems from the five-element generation/overcoming cycles plus yin/yang polarity (e.g. 甲日见丙为食神, 甲日见庚为七杀).
* **Five Stem Combinations (五合) layer:** `CyclicVariable.is_stem_combining(other)` checks whether two stems form a Wu He pair (Jia/Ji, Yi/Geng, Bing/Xin, Ding/Ren, Wu/Gui), which is exactly a stem index difference of 5 mod 10. `stem_combination_element(other)` gives the element the pair transforms into (Jia/Ji to Earth, Yi/Geng to Metal, Bing/Xin to Water, Ding/Ren to Wood, Wu/Gui to Fire), or None when the stems do not combine.
* **Six Combinations (六合) layer:** `CyclicVariable.is_combining(other)` checks whether two branches form a Liu He pair (Zi/Chou, Yin/Hai, Mao/Xu, Chen/You, Si/Shen, Wu/Wei), which is exactly a branch index sum of 1 mod 12. `combining_element(other)` gives the element the pair transforms into (Zi/Chou to Earth, Yin/Hai to Wood, Mao/Xu to Fire, Chen/You to Metal, Si/Shen to Water, Wu/Wei to Earth), or None when the branches do not combine.
* **Three Harmony (三合) layer:** `CyclicVariable.is_harmonizing(other)` checks whether two branches sit in the same San He triad (Zi/Chen/Shen, Chou/Si/You, Yin/Wu/Xu, Hai/Mao/Wei), which is exactly agreement mod 4 of the branch indices. `harmonizing_element(other)` gives the element the triad transforms into (Shen/Zi/Chen to Water, Si/You/Chou to Metal, Yin/Wu/Xu to Fire, Hai/Mao/Wei to Wood), or None when the branches do not harmonize.
* **Three Meetings (三会) layer:** `CyclicVariable.is_meeting(other)` checks whether two branches sit in the same San Hui triad (Yin/Mao/Chen, Si/Wu/Wei, Shen/You/Xu, Hai/Zi/Chou), the four seasonal triples starting at Yin, which is exactly agreement of ((branch − 2) mod 12) // 3. `meeting_element(other)` gives the element the triad transforms into (Yin/Mao/Chen to Wood, Si/Wu/Wei to Fire, Shen/You/Xu to Metal, Hai/Zi/Chou to Water), or None when the branches do not meet.
* **Stem Clash (天干相冲) layer:** `CyclicVariable.is_stem_clashing(other)` checks whether two stems form a clashing pair (Jia/Geng, Yi/Xin, Bing/Ren, Ding/Gui), which is exactly a stem index difference of 6; the Earth stems Wu and Ji clash with nothing.
* **Branch element:** each pillar exposes the WuXing of its branch (`branch_element`, e.g. Zi is Water, Yin is Wood), serialized in `to_json()` alongside the stem element.
* **Polarity:** each pillar exposes its Yin or Yang polarity (`polarity`, e.g. JiaZi is Yang, YiChou is Yin), serialized in `to_json()`. Stem and branch parity always agree in a valid pillar, so the parity of the cycle index gives both.
* **Void Branches (空亡) layer:** each pillar exposes the two branches void in its decade (`void_branches` and `void_branches_cn`, serialized in `to_json()`). Ten stems over twelve branches leave two branches unused per Jia decade: JiaZi through GuiYou void Xu and Hai, JiaXu through GuiWei void Shen and You, and so on through the six decades.
* **Six Harms (六害) layer:** `CyclicVariable.is_harming(other)` checks whether two branches form a Liu Hai pair (Zi/Wei, Chou/Wu, Yin/Si, Mao/Chen, Shen/Hai, You/Xu), which is exactly a branch index sum of 7 mod 12.
* **Three Punishments (三刑) layer:** `CyclicVariable.is_penalizing(other)` checks whether this branch penalizes the other in the San Xing relation. Unlike the other branch relations it is directed: Yin penalizes Si, Si penalizes Shen, Shen penalizes Yin, and likewise Chou, Wei and Xu in turn; Zi and Mao punish each other, and Chen, Wu, You and Hai punish themselves.
* **Six Breaks (六破) layer:** `CyclicVariable.is_breaking(other)` checks whether two branches form a Liu Po pair (Zi/You, Chou/Chen, Yin/Hai, Mao/Wu, Si/Shen, Wei/Xu). Every break pair sits three places apart but only half of those pairs break, so the partner is tabled rather than derived from distance; Yin/Hai and Si/Shen combine and break at the same time.
* **NaYin (纳音) layer:** each pillar exposes its classical NaYin name and element (30 attributes over the 60 pillars), serialized in `to_json()`.
* **Hidden Stems (藏干) layer:** each pillar exposes the stems stored inside its branch, main qi (本气) first — e.g. Zi hides only Gui, Chou hides Ji, Gui and Xin. Available as `hidden_stems` and `hidden_stems_cn`, and serialized in `to_json()`.
* **JSON round trip:** `CyclicVariable.from_json(pillar.to_json())` rebuilds the same pillar; a `label_cn` that disagrees with the index is rejected.

---

## 📂 Module Architecture

The library is designed with strict Separation of Concerns (SoC):

| Module | Description | Design Pattern / Focus |
| :--- | :--- | :--- |
| `astronomy.py` | Physics engine. Calculates EoT, solar longitude $\lambda$, and solar declination $\delta$. | Pure functions, stateless scientific computing. |
| `cyclic_math.py` | Mathematical kernel. Defines the `CyclicVariable` class. | Memory optimization (`__slots__`), Operator Overloading. |
| `converter.py` | The main integration layer. Maps physics to cyclic vectors. | Factory Pattern, Dependency Injection ready. |

---

## 📦 Installation

```bash
git clone https://github.com/shilinliu00/Chronos-Core.git
cd Chronos-Core
pip install -e .
```

Requires Python 3.9+. No runtime dependencies.

## ⚡ Quick Start

```python
from datetime import datetime, timezone
from chronos.converter import TemporalCoordinateEngine
from chronos.cyclic_math import CyclicVariable

# 1. Initialize engine with strict astronomical physics corrections
engine = TemporalCoordinateEngine(use_astronomy_correction=True)

# 2. Input: UTC time and observer longitude (e.g. Wall Street, NYC)
event_time = datetime(2024, 2, 4, 14, 30, tzinfo=timezone.utc)
nyc_longitude = -74.0060

# 3. Extract 4-dimensional cyclic coordinates
result = engine.get_coordinates(event_time, longitude=nyc_longitude)

# 3b. Batch conversion: one result dict per input, in input order
batch = engine.convert_many(
    [datetime(2024, 1, 1, 12, tzinfo=timezone.utc),
     datetime(2024, 6, 15, 12, tzinfo=timezone.utc)],
    longitude=nyc_longitude,
)

print(result["metadata"]["solar_longitude_deg"])          # 315.26...
print(result["metadata"]["solar_term"])                  # LiChun
print(result["metadata"]["solar_term_cn"])               # 立春
print(result["metadata"]["solar_term_type"])             # Jie
print(result["metadata"]["solar_declination_deg"])         # -16.29...
print(result["metadata"]["equation_of_time_minutes"])      # -14.159
print(result["coordinates"]["day"]["label_cn"])           # 戊戌
print(result["coordinates"]["hour"]["stem"])              # Xin

# 4. O(1) relational computation on the cycle
day = CyclicVariable(result["coordinates"]["day"]["index"])
if day.is_clashing(CyclicVariable(4)):
    print("Phase shift (clash) detected")
```

See `examples/quick_start.py` for the full runnable example.

### `use_astronomy_correction`

- `True` (default): input UTC is converted to true solar time (longitude
  offset + Equation of Time) before deriving Day/Hour pillars. Year/Month
  pillars always use the exact solar longitude, which is
  location-independent.
- `False`: pillars follow the UTC clock directly (no EoT correction).
  Useful for testing and for hand-verifiable expectations.

### Input datetime convention

`get_coordinates` expects a UTC datetime. Naive datetimes are assumed to
be UTC; timezone-aware datetimes are converted to UTC before the
pipeline runs, so passing local time (e.g. `+08:00`) can never shift the
Day/Hour pillars by mistake. The `gregorian_utc` metadata field always
reports the normalized UTC instant.

## 🧪 Testing

```bash
pip install -r requirements.txt
PYTHONPATH=src pytest tests/ -q
```

242 tests, 100% coverage. Day-pillar anchors are cross-checked against
published perpetual calendars (万年历): `2024-01-01 = 甲子日`; the solar
longitude kernel is validated against the true moments of the 2024 solar
terms (max error 0.006°, ≈ 25 seconds of time); Equation-of-Time extrema
match the known February minimum (≈ −14 min) and November maximum
(≈ +16 min).

## ⚠️ Known Limitations

- **Solar-term boundary precision.** The simplified VSOP87 longitude is
  accurate to ~0.006°, so a Year/Month pillar can flip within roughly
  ±1 minute of the true solar-term moment. Expectations near boundaries
  (e.g. the exact minute of 立春) should allow for this.
- **Late Zi hour convention.** 23:00–24:00 is treated as Zi hour of the
  *current* day. Some BaZi schools roll it into the next day; this engine
  deliberately does not. Symmetrically, 00:00–01:00 is Zi hour of the day
  that just began.
- **Equation of Time** uses the Smart (1977) approximation (±0.5 min),
  adequate for pillar boundaries but not for arc-second work.

## 📄 License

MIT
