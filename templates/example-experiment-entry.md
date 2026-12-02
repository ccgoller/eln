# Experiment Entry: 16S rRNA Colony PCR Annealing Temperature Optimization

> [!NOTE]
> **Worked Example:** This sample entry illustrates how to fill out [`templates/experiment-entry.md`](experiment-entry.md) with reproducible details, clear tables, protocol deviations, and accessible image descriptions. Replace these example details with your own experimental data.

**Date:** 2026-09-14  
**Experimenter:** Alex Rivera  
**Lab Partner(s):** Jordan Patel  
**Course / Project:** Undergraduate Microbiology CURE — Soil Isolate Identification  
**Entry / Sample ID:** Entry #04 — Isolate `SOIL-26-B4`  

---

## Objective

Determine the optimal annealing temperature (52 °C, 55 °C, or 58 °C) for amplifying the ~1,500 bp 16S rRNA gene from soil bacterial isolate `SOIL-26-B4` using universal primers 27F and 1492R.

---

## Hypothesis

An annealing temperature of **55 °C** will produce a single crisp ~1,500 bp amplicon without the non-specific lower-molecular-weight bands observed at 50 °C during our previous trial.

---

## Materials, Reagents, and Equipment

| Item | Lot # / Version | Quantity / Concentration | Source / Instrument Settings |
| :--- | :--- | :--- | :--- |
| OneTaq 2X Master Mix with Standard Buffer | NEB Lot #10194822 | 12.5 µL per 25 µL reaction | New England Biolabs (M0482S) |
| Forward primer 27F (`5'-AGAGTTTGATCMTGGCTCAG-3'`) | IDT #448210 | 0.5 µL (10 µM stock; 0.2 µM final) | Stored at −20 °C |
| Reverse primer 1492R (`5'-TACGGYTACCTTGTTACGACTT-3'`) | IDT #448211 | 0.5 µL (10 µM stock; 0.2 µM final) | Stored at −20 °C |
| Template colony lysate (`SOIL-26-B4`) | Picked 2026-09-14 | 1.0 µL boiled lysate | Grown on R2A agar, 28 °C, 48 h |
| Nuclease-free H<sub>2</sub>O | Ambion #240811 | 10.5 µL per reaction | Molecular-biology grade |
| Positive control (`E. coli` K-12 gDNA) | Lab stock #EC-09 | 1.0 µL (20 ng/µL) | Course control |
| Bio-Rad T100 Thermal Cycler | Bench #3 | Gradient 52–58 °C, 30 cycles | Heated lid at 105 °C |

---

## Protocol

Based on our lab's standard colony PCR procedure (`protocols/protocol-16s-colony-pcr.md`).

**Deviations from standard protocol:**
- Ran a 3-temperature annealing gradient (**52 °C, 55 °C, 58 °C**) instead of a single fixed 50 °C annealing step to eliminate faint non-specific bands seen in Entry #03.
- Extended initial denaturation from 3 min to **5 min at 95 °C** to improve cell lysis for Gram-positive-like colonies.

**Thermal cycler program:**
1. Initial denaturation: 95 °C for 5 min (1 cycle).
2. Amplification (30 cycles): 95 °C for 30 s → Annealing gradient (52 / 55 / 58 °C) for 30 s → Extension 68 °C for 90 s.
3. Final extension: 68 °C for 5 min; hold at 4 °C.
4. Verified 5 µL of each reaction on a 1.0% agarose gel (1X TAE, SYBR Safe, 100 V for 35 min) alongside a 1 kb DNA ladder.

---

## Observations and Raw Data

| Time | Step / Condition | Observation |
| :---: | :--- | :--- |
| 13:15 | Colony picking | Selected single isolated cream-colored colony (~2 mm diameter) from R2A plate `SOIL-26-B4`; suspended in 50 µL nuclease-free water and boiled 5 min at 95 °C. |
| 13:30 | Reaction setup | Prepared 6-reaction master mix (3 temperatures × isolate, plus 1 positive control at 55 °C, 1 no-template negative control at 55 °C, and 1 extra for pipetting error) on ice. |
| 13:42 | Thermal cycler start | Verified tubes were firmly capped; no air bubbles visible. Run completed at 15:18. |
| 15:25 | Gel electrophoresis | Loaded 5 µL ladder (Lane 1) and 5 µL per sample (Lanes 2–6). Slight sample diffusion noted in Lane 4 (58 °C) due to shallow well, but dye remained inside well. |

**Raw data files (example paths in `data/`):**
- `../data/2026-09-14_16s-pcr-gel-raw.tif` *(unmodified gel imager capture)*
- `../data/2026-09-14_nanodrop-readings.csv` *(post-cleanup quantification, planned for next session)*

---

## Results

| Lane | Sample | Annealing Temp | Observed Band(s) | Quality Assessment |
| :---: | :--- | :---: | :--- | :--- |
| 1 | 1 kb DNA Ladder | — | Clear reference bands (500 bp–10 kb) | Valid size reference |
| 2 | `SOIL-26-B4` | 52 °C | Strong ~1,500 bp band + faint ~600 bp smear | Minor non-specific product |
| 3 | `SOIL-26-B4` | 55 °C | Single strong, crisp ~1,500 bp band | **Optimal — ready for cleanup** |
| 4 | `SOIL-26-B4` | 58 °C | Faint ~1,500 bp band only | Lower yield |
| 5 | Positive control (`E. coli`) | 55 °C | Single strong ~1,500 bp band | Assay confirmed working |
| 6 | Negative control (H<sub>2</sub>O) | 55 °C | No bands visible | No reagent contamination |

*(In a real notebook, embed your annotated gel image here using descriptive alt text, e.g., `![1% agarose gel showing 16S rRNA PCR products for isolate SOIL-26-B4 at 52, 55, and 58 degrees Celsius with cleanest 1,500 bp band at 55 degrees Celsius](../data/2026-09-14_16s-pcr-gel-annotated.png)`.)*

---

## Discussion

- **Objective check:** Achieved — we identified an optimal annealing temperature that cleanly amplifies the target 16S rRNA gene from `SOIL-26-B4`.
- **Hypothesis check:** Supported — **55 °C** eliminated the ~600 bp non-specific band seen at 52 °C while maintaining high yield compared to 58 °C.
- **Controls:** Both positive and negative controls behaved as expected, confirming primer activity and absence of contamination.
- **Improvements:** Next time, wait 15 minutes longer for the agarose gel comb to set before removing it so wells stay deep and uniform (preventing the minor diffusion seen in Lane 4).

---

## Next Steps

- [x] Store remaining 20 µL of the 55 °C PCR product (`SOIL-26-B4`) at −20 °C in Box B, Slot C3.
- [ ] Perform ExoSAP-IT or spin-column PCR cleanup on the 55 °C product during next lab session.
- [ ] Quantify cleaned amplicon on NanoDrop and prepare Sanger sequencing submission (27F primer).

---

## References

- Previous troubleshooting entry: `2026-09-07_initial-16s-pcr.md` (Entry #03).
- Lane, D. J. (1991). 16S/23S rRNA sequencing. In *Nucleic Acid Techniques in Bacterial Systematics*, pp. 115–175.

---

## Example Commit Message for This Entry

```text
Complete entry: 16s-pcr-optimization — 55C identified as optimal annealing temp
```
