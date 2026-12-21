# From steel strain to bond stress

The RC1#1 and G83-2 viewers show how distributed fibre optic strain measurements in reinforced concrete ties are used to estimate local bond stress during tensile loading. For BA1#1, the bare bar extracted from RC1#1, processing ends with the average axial strain from opposite sides of the bar.

## Data availability

We share data from the three specimens listed below solely to let readers verify the suitability of the selected data-processing parameters. We will release the complete dataset covering all specimens only after the related papers are publicly available in full.

| Specimen | Manuscript title | Viewer and guide |
| --- | --- | --- |
| **RC1#1** | 1. Crack-governed non-uniform bond behaviour in corroded reinforced concrete using distributed fibre optic sensing | [Reloading to 80 kN](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/) · [Guide](#reloading-to-80-kn) |
| **RC1#1** | 2. True localization of bond characteristics and load transfer in corroded reinforced concrete | [Full test](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/full.html) · [Guide](#full-test) |
| **BA1#1** | 1. Crack-governed non-uniform bond behaviour in corroded reinforced concrete using distributed fibre optic sensing<br>2. True localization of bond characteristics and load transfer in corroded reinforced concrete | [Open BA1#1](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/) · [Guide](#ba11-viewer-guide) |
| **G83-2** | 3. Electric current pathways in corrosion-induced deterioration of reinforced concrete | [Open G83-2](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/) · [Guide](#g83-2-viewer-guide) |

**Manuscript milestones**

- **Manuscript 1** — First draft completed in April 2026.
- **Manuscript 2** — First draft completed in June 2026. Preprint submitted on 13 December 2026.
- **Manuscript 3** — First draft completed in November 2026.

## Method sources

The derivation of local bond stress from the change in steel axial force along the bar follows [Fernández Ruiz, Muttoni and Gambarova (2007)](https://doi.org/10.1061/%28ASCE%290733-9445%282007%29133%3A10%281364%29). The processing of distributed strain measurements draws on [Galkovski, Mata-Falcón and Kaufmann (2023)](https://doi.org/10.1016/j.engstruct.2023.116467).

[Bado, Casas and Kaklauskas (2021)](https://doi.org/10.1016/j.engstruct.2020.111385) tracked reinforcement strain during loading. Their work inspired the idea of matching each measured fibre strain profile to the corresponding tensile load. [Cao’s 2025 licentiate thesis](https://www.diva-portal.org/smash/record.jsf?pid=diva2%3A1935130) describes the preliminary corrosion and tensile tests that informed this work.

## RC1#1 viewer guide

### Reloading to 80 kN

The [viewer for manuscript 1](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/) focuses on the 0–80 kN reloading stage after the 30 kN preload cycle. It covers 84.723–178.623 s on the original test clock and stops before the hold. The measured peak during reloading was 79.699 kN.

Click the load curve or enter a target load and select **Find**. The viewer selects the nearest available frame or group. The 2,932 optical frames (2648–5579) and 73 processed groups (65–137) retain their original numbers so you can match them to the full test.

### Full test

The [viewer for manuscript 2](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/full.html) includes all 20,806 optical frames and 515 processed groups. To compare profiles at the same nominal load on different branches, select a stage under **Playback range** and use **Find** on each branch.

### Using either viewer

Select **Entire highlighted stage** to overlay the processed groups in steps 2–4. Select a curve to inspect its values or export its CSV. For offline use, open [index.html](index.html) for reloading or [full.html](full.html) for the full test. Keep the **measurements** folder beside both files.

1. **Fibre strain viewer** shows raw strain at 3,343 fibre positions. Missing readings appear as gaps.
2. **Time, load and strain** pairs grouped optical profiles with interpolated machine loads and shows the strain before and after outlier removal.
3. **Mirror-averaged strain** aligns the two fibre runs, reverses the second and averages them. Interpolation can bridge gaps between retained measurements.
4. **Strain gradient and bond stress** shows how smoothing and differentiation affect the profile. The CSV includes intermediate values and the active settings.

### Time coverage and grouping for the full test

| Record | Coverage relative to the first optical frame |
| --- | --- |
| Optical strain | 0–666.151 s |
| Applied load | 10.323–675.023 s, 6,648 readings |
| Measured peak load | 149.727 kN at 463.323 s |

The raw view covers all three cycles, including holds and unloading. Processing uses every fifth optical frame, giving 4,161 frames in 515 groups. The six main ramps retain five seconds of context on each side. Grey bands mark intervals covered by only one instrument. Eight groups precede the load record and have no mean load.

### Calculation and verification

For strain in microstrain and distance in metres, Eq. (3) gives the stress in MPa before final filtering by multiplying the spatial strain gradient by 0.001. This factor uses a steel modulus of 200 GPa and a nominal bar diameter of 20 mm. Positive stress corresponds to increasing strain along the bar axis. Each step includes expandable calculation details.

- The [parameter record](parameters/RC1-1_parameters.json) documents the alignment and demonstration settings. The viewer embeds a copy.
- The [20 kN examples](example_data/RC1-1_demo_20kN.csv) provide Python reference profiles for preloading, unloading from 30 kN and reloading towards 80 kN. The actual group means are approximately 20.40, 19.97 and 20.83 kN.
- The HTML contains the numerical routines, optical timestamps, load history, group membership and filter coefficients. Each measurement block stores up to 256 consecutive frames as losslessly compressed signed integers in tenths of a microstrain, with a separate missing-value code.

The browser calculations were compared point by point with the Python analysis for 515 groups under three parameter combinations. The largest absolute difference in final bond stress was below 5 × 10⁻¹⁰ MPa. Comparison with the source curves for Figs. 4(c) and 5(a) is pending. The reference controls use demonstration settings.

## BA1#1 viewer guide

1. Select a frame on the load history to inspect the strain measured along the bare bar. To compare it with RC1#1, choose the same nominal load on the same loading or unloading branch. The two tests have independent clocks.
2. In **Time, load and strain**, compare the grouped profiles before and after outlier removal and check the corresponding tensile load.
3. In **Mirror-averaged strain**, compare the two aligned fibre traces with their mean. This mean is the final axial strain profile. Export the selected group as CSV to inspect the paired readings at each position. [BA1#1 processing notes](BA1-1/README.md)

## G83-2 viewer guide

The viewer opens at 89.54 kN. Select one of the 91 paper profiles by load and time. Steps 1–3 let you trace it back through the aligned strain profiles, synchronised load record and original optical measurements.

In step 4, change one setting, such as **Filter calculated stress**, and compare the result with the dashed curve calculated using the paper settings. The readout shows the peak absolute stress and the largest pointwise difference along the bar. Use **Reset to paper settings** before testing another parameter, or **Copy view link** to share the current comparison. [G83-2 processing notes and numerical checks](G83-2/README.md)

## Interpreting parameter sensitivity

In the RC1#1 and G83-2 viewers, select a load and loading branch and vary one smoothing or differentiation setting at a time. Compare both the height and the position of each bond stress peak. A change in peak height affects a claim about its magnitude. A claim about where load transfer is concentrated depends on whether the same region stands out across settings.

The distinction between finding a discrepancy and judging its effect on a conclusion also arises in discussions of research assessment. See [Wilcox’s report on error detection in clinical research](https://www.science.org/content/article/scienceadviser-clinical-research-ai-tops-scientists-spotting-mistakes) (*ScienceAdviser*, 10 November 2026) and [Porsdam Mann et al. on the role of expert judgement in AI-assisted peer review](https://doi.org/10.1016/j.patter.2026.101751) (*Patterns*, 2026, 101751).
