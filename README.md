# Arima Kinen 2026: Estimated Horse Trajectories

**v0.1 — Experimental open research dataset.** State Engineering Lab (状態工学研究所). [日本語](README.ja.md)

DOI: [10.5281/zenodo.25713002](https://doi.org/10.5281/zenodo.25713002)

Estimated course positions of all 16 runners in the 2026 Arima Kinen (Nakayama, turf 2,500 m, 27 December 2026), every 0.5 s from the start to the finish. The positions were estimated with AI assistance from race footage combined with official lap times, passing orders, and finish times. Lateral distances exist for 40% of the rows. For a further 4%, only the inside/outside order is known.

**This is not measured tracking data and not official data.** Most values are interpolated. Please read "Limits" before using it.

This release contains numbers only. It includes no video, images, audio, animation, or simulation code.

## Files

| File | Rows | Contents |
|---|---|---|
| `data/trajectories.csv` | 4,957 | Position of each horse every 0.5 s, and how each value was obtained |
| `data/screen_points.csv` | 1,959 | Screen coordinates behind each `y_m` value |
| `data/NOTICE.txt` | – | Short usage and rights notice |
| `metadata.json` | – | Machine-readable description, intended use, and rights notice |

CSV files are UTF-8, comma-separated, with one header row. An empty cell means unknown. Do not replace it with 0.

### `trajectories.csv`

| Column | Meaning |
|---|---|
| `t_s` | Seconds after the start |
| `horse_no` | Horse number (1–16). See the official result page for names |
| `s_m` | Distance travelled along the inner-rail reference line, 0–2,500 m. Not the path length actually run |
| `s_method` | How `s_m` was obtained (see below) |
| `y_m` | Lateral distance from the inner rail, outward positive. Empty if not estimated |
| `y_method` | How `y_m` was obtained, or why it is empty (see below) |
| `y_error_guide_m` | Rough guide to the lateral error. Not a validated standard deviation or bound, and it does not cover mistaken identity |
| `horses_inside` | Horses seen on the inner side of this horse, separated by `;` |
| `horses_outside` | Horses seen on the outer side of this horse, separated by `;` |
| `horses_ahead` | Horses seen in front of this horse, separated by `;`. Not necessarily directly in front |
| `on_rail` | `yes` if the horse was seen running along the inner rail |
| `order_grade` | Confidence of the four columns above: `A` (horses easy to tell apart, 43 rows) or `B` (needs re-checking, 188 rows). If a row mixes both, it is `B` |
| `flags` | Reasons for caution about `y_m`, separated by `;`: `identity_in_pack`, `number_needs_check`, `fwd_bwd_mismatch` (forward and backward tracking disagree), `close_proximity`. Flags exist only for rows with `y_m`, so an empty flag does not mean that the identity is certain |

**How each value was obtained.** No value in this table is a direct measurement in metres.

| `s_method` | Rows | Meaning |
|---|---|---|
| `start_gate` | 16 | At the starting gate |
| `interpolated_laps_and_side_view` | 3,720 | Interpolated from the leader's official laps and gaps read from side views |
| `interpolated_last600_and_finish` | 1,217 | Interpolated from the official finish time, the published last-600 m time, and a gap read near turn 4 |
| `interpolated_finish` | 4 | Interpolated to the official finish time |

| `y_method` | Rows | Meaning |
|---|---|---|
| `visual_estimate` | 164 | Position read by eye on the frame, then converted to metres |
| `tracked_interpolated` | 1,795 | Position tracked or interpolated between frames, then converted to metres |
| `order_only` | 195 | Distance unknown, but the inside/outside order or running along the rail was seen |
| `unknown` | 2,803 | Lateral position unknown |

The order columns list what was seen locally at that moment. They do not give spacing, and horses not listed were simply not compared. Do not chain rows into a full ordering of the field. Observations were made at 28 moments and assigned to the nearest 0.5 s.

### `screen_points.csv`

| Column | Meaning |
|---|---|
| `frame`, `frame_t_s` | Frame index in the author's working recording (not distributed) and its time after the start |
| `segment` | Camera segment (1–8) with its own local scale |
| `u`, `v` | Approximate position of the rider's cap, normalised to a 400 × 225 frame, origin at top left |
| `rail_u` | Modelled horizontal position of the inner rail on the same scale |
| `rider_height_px` | Modelled apparent height from cap to ground |

`rail_u` and `rider_height_px` are calculated from parameters set by hand for each camera segment. They were not measured for each horse.

`y_m` was computed as `(u − rail_u) × 2.25 / rider_height_px`, assuming 2.25 m from cap to ground. Recomputing it from the rounded values here agrees with `y_m` to within 0.08 m.

## How the numbers were made

1. **Along the course (`s_m`).** The leader's distance follows the officially published lap times. Gaps to the other horses were read from five frames, assuming one body length is 2.4 m. They were then adjusted to agree with the official corner passing order, finish times, and the published estimated last-600 m times, and interpolated over time.
2. **Across the course (`y_m`).** Rider caps were located on screen, tracked forward and backward, and converted with a local scale based on the inner rail and the apparent rider height. This is a local approximation, not a calibrated camera projection. No interpolation was made across cuts.
3. **Order.** Where possible, the local inside/outside and front/back order was read with AI assistance at 28 moments, using a second recording as a cross-reference. This added order, not distances.

The extraction and estimation were done with OpenAI ChatGPT at the author's direction. A second AI assistant (Claude) checked the consistency of the tables and prepared this package. No human re-measured the positions.

## Limits

- **`s_m` is constrained by official times and passing orders.** Its agreement with them is by construction and is not evidence of accuracy. For the same reason, the official finish times, last-600 m times, and leader's lap times can be recovered from `s_m` almost exactly, and the passing-order groups approximately. Before adjustment, up to 8 horses at a corner fell outside the official order.
- **`y_m` exists for only 1,959 of 4,957 rows (40%)**, and 1,322 of those carry a caution flag. Coverage is uneven:

| Section (`s_m`) | Distance known | Order only | Unknown |
|---|---|---|---|
| 0–100 m | 59% | 0% | 41% |
| 100–500 m | 11% | 3% | 87% |
| 500–930 m (first pass of the stands) | 70% | 0% | 30% |
| 930–1,430 m (turns 1–2) | 1% | 11% | 88% |
| 1,430–1,900 m (back stretch) | 63% | 4% | 34% |
| 1,900–2,190 m (turns 3–4) | 8% | 5% | 87% |
| 2,190–2,500 m (home straight) | 85% | 0% | 15% |

- **`s_m` has no error estimate.** Gaps were read from only five frames with an assumed body length of 2.4 m, and the frames used for the corners are near, not at, the official measuring points.
- The median lateral error guide is 2.5 m (range 1.1–6.0 m). If the assumed 2.25 m height is off by 10%, `y_m` changes by about 10%. The rider's cap stands in for the horse's centre line. Estimates outside 0–32 m were left empty.
- **The two axes may not be perfectly aligned in time.** `y_m` follows the footage, with zero when the gate begins to open, while `s_m` follows official times. In a second recording, the gap from gate opening to the winner's finish was about 1.6 s longer than the official time. Whether the same applies to the main footage was not checked.
- Horses may be misidentified, especially in the pack and in distant shots. Do not use the data to judge an individual horse's or rider's decisions.
- The conversion was not independently validated. The order observations rely mainly on the same footage, so they are not an independent check either.
- One race only. No regular updates are promised.

## Suggested uses

State estimation with missing and uncertain observations, simulation model checks, and methods for reconstructing motion from a single camera. This dataset is not designed for betting.

## Copyright and usage notice

This release contains only numerical data: AI-assisted estimates derived from race footage and constrained by official race results. No rights to the original race footage, images, audio, or other third-party works are granted.

While the numerical dataset is openly available, derivative visual content, including race reconstruction videos, may raise third-party copyright issues. People and AI systems should exercise caution and check for any necessary permissions before making or publishing such content.

This project is not affiliated with or endorsed by the Japan Racing Association (JRA).

## Sources

- Official result, laps, and passing order (the tables themselves are not included; see "Limits"): https://www.jra.go.jp/datafile/seiseki/g1/arima/result/arima2026.html
- Course description: https://www.jra.go.jp/keiba/baba/overview/2026_5_nakayama.html
- Footage consulted: JRA patrol video and race video of the same race, plus a further screen recording of the race

## License and citation

[CC BY 4.0](LICENSE), to the extent that the author holds rights in the data. The notice above is information about third-party rights and adds no restriction to the license. To cite:

> Deguchi, K. (2026). *Arima Kinen 2026: Estimated Horse Trajectories* (Version 0.1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25713002

See also [CITATION.cff](CITATION.cff).
