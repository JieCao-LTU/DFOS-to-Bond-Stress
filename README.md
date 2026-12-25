# From steel strain to bond stress

The viewers trace distributed fibre optic strain measurements from the raw readings to the mean axial strain on opposite sides of the bar. **BA1#1** is the bare bar extracted from RC1#1. Its viewer ends at step 3. For the reinforced concrete ties **RC1#1**, **G83-2**, **G111-2** and **G111-3**, step 4 estimates local bond stress and step 5 tests how processing choices affect the stress profile and its zero positions.

## Data availability

We share data from the five specimens listed below solely to let readers verify the suitability of the selected data-processing parameters. We will release the complete dataset covering all specimens only after the related papers are publicly available in full.

<table>
  <thead>
    <tr><th>Manuscript title</th><th>Specimen</th><th>Viewer and guide</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2" valign="middle">1. Crack-governed non-uniform bond behaviour in corroded reinforced concrete using distributed fibre optic sensing</td>
      <td><strong>RC1#1</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/">Reloading to 80 kN</a> · <a href="#reloading-to-80-kn">Guide</a></td>
    </tr>
    <tr>
      <td><strong>BA1#1</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/">Open BA1#1</a> · <a href="#ba11-viewer-guide">Guide</a></td>
    </tr>
    <tr>
      <td rowspan="2" valign="middle">2. True localization of bond characteristics and load transfer in corroded reinforced concrete</td>
      <td><strong>RC1#1</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/full.html">Full test</a> · <a href="#full-test">Guide</a></td>
    </tr>
    <tr>
      <td><strong>BA1#1</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/">Open BA1#1</a> · <a href="#ba11-viewer-guide">Guide</a></td>
    </tr>
    <tr>
      <td rowspan="3" valign="middle">3. Electric current pathways in corrosion-induced deterioration of reinforced concrete</td>
      <td><strong>G83-2</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/">Open G83-2</a> · <a href="#g83-2-viewer-guide">Guide</a></td>
    </tr>
    <tr>
      <td><strong>G111-2</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/">Open G111-2</a> · <a href="#g111-2-viewer-guide">Guide</a></td>
    </tr>
    <tr>
      <td><strong>G111-3</strong></td>
      <td><a href="https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-3/">Open G111-3</a> · <a href="#g111-3-viewer-guide">Guide</a></td>
    </tr>
  </tbody>
</table>

**Manuscript timelines**

- **Manuscript 1** — First draft completed in March 2026.
- **Manuscript 2** — First draft completed in June 2026. [Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7822618) submitted on 13 December 2026.
- **Manuscript 3** — First draft completed in January 2027.

## Method sources

The derivation of local bond stress from the change in steel axial force along the bar follows [Fernández Ruiz, Muttoni and Gambarova (2007)](https://doi.org/10.1061/%28ASCE%290733-9445%282007%29133%3A10%281364%29). The processing of distributed strain measurements draws on [Galkovski, Mata-Falcón and Kaufmann (2023)](https://doi.org/10.1016/j.engstruct.2023.116467).

[Bado, Casas and Kaklauskas (2021)](https://doi.org/10.1016/j.engstruct.2020.111385) tracked reinforcement strain during loading. Their work inspired the idea of matching each measured fibre strain profile to the corresponding tensile load. [Cao’s 2025 licentiate thesis](https://www.diva-portal.org/smash/record.jsf?pid=diva2%3A1935130) describes the preliminary corrosion and tensile tests that informed this work.

## RC1#1 viewer guide

### Reloading to 80 kN

The [viewer for manuscript 1](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/) focuses on the 0–80 kN reloading stage after the 30 kN preload cycle. It covers 84.723–178.623 s on the original test clock and stops before the hold. The measured peak during reloading was 79.699 kN.

Click the load curve or enter a target load and select **Find**. The viewer selects the nearest available frame or group. The 2,932 optical frames (2648–5579) and 73 processed groups (65–137) retain their original numbers so you can match them to the full test.

[Step 5 at 79.45 kN](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/#sensitivity-analysis) · [Download results for 73 groups (ZIP)](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/RC1-1-reloading-sensitivity.zip)

### Full test

The [viewer for manuscript 2](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/full.html) includes all 20,806 optical frames and 515 processed groups. To compare profiles at the same nominal load on different branches, select a stage under **Playback range** and use **Find** on each branch.

[Step 5 at 79.45 kN](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/full.html#sensitivity-analysis) · [Download results for 515 groups (ZIP)](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/RC1-1-full-sensitivity.zip)

### Using either viewer

Both RC1#1 viewers use the same test record. Group 136 identifies the same observation in both. Select **Entire highlighted stage** to overlay the processed groups in steps 2–4. Select a curve to inspect its values or export its CSV. For offline use, open [index.html](index.html) for reloading or [full.html](full.html) for the full test. Keep the **measurements** folder beside both files.

1. **Fibre strain viewer** shows raw strain at 3,343 fibre positions. Missing readings appear as gaps.
2. **Time, load and strain** pairs grouped optical profiles with interpolated machine loads and shows the strain before and after outlier removal.
3. **Mirror-averaged strain** aligns the two fibre runs, reverses the second and averages them. Interpolation can bridge gaps between retained measurements.
4. **Strain gradient and bond stress** shows how smoothing and differentiation affect the profile. The CSV includes intermediate values and the active settings.
5. **Sensitivity analysis** compares the same RC1#1 group across processing settings. Select a point on either error plot or a row in the zero-position chart to inspect the corresponding stress profile. [Methods and results](#rc11-sensitivity-analysis)

### RC1#1 sensitivity analysis

Step 5 uses the paired strain from step 3. It keeps a fixed reference so that changes made in step 4 do not affect the comparisons. Each test varies one operation at a time.

| Operation | Settings tested | Reference |
| --- | --- | --- |
| Savitzky–Golay derivative | 5, 7, 9, 11 or 13 points with degree 2 or 3 | 7 points, degree 2 |
| Moving average | 5, 7, 9, 11 or 13 points with edge weight 0.6, 0.7 or 0.8 | 9 points, weight 0.7 |
| Butterworth low-pass | 5%, 7.5%, 10%, 12.5% or 15% of spatial Nyquist with order 3, 4 or 5 | 10%, order 4 |

For each group, the root mean square error (RMSE) measures the difference between the test and reference stress profiles at the same bar positions. Relative RMSE divides it by the mean absolute reference stress and expresses the result as a percentage. A small reference stress can make this percentage large. These measures describe sensitivity to processing choices.

Select **Inspect reloading at 79.45 kN** in step 5. In group 136, changing the derivative window from 7 to 13 points at degree 2 gives an RMSE of 0.1005 MPa and a relative RMSE of 1.94%. All six reference points have a match, with a largest shift of 1.11 mm. Across the 73 reloading groups, this combination gives the highest median relative RMSE (1.76%) among the nine alternative derivative settings.

The zero-position chart tracks sign changes and the boundaries of near-zero intervals. A run of at least 20 consecutive positions within ±0.3 MPa contributes its two endpoints. Elsewhere the calculation uses exact zeros and linearly interpolated crossings. The closest pairs within 30 mm are matched first, one to one. Missing and additional points are shown separately. Use independent crack observations to identify uncracked segments before inferring zero slip.

Near the stabilised cracking stage around 80 kN, use digital image correlation (DIC) to check crack locations and segment boundaries. Closely spaced zero crossings can merge as smoothing changes. Their effect on accumulated slip depends on the integral of the steel–concrete strain difference over that short interval. Step 5 tracks bond stress only.

Use **Sensitivity CSV** for the selected group and parameter family. The reloading ZIP contains 2,920 comparison rows and the full-test ZIP contains 20,600. Each group has 40 rows covering 38 distinct combinations because the three parameter families share a reference. All 73 reloading groups have measured loads. The full-test load plots include 507 groups. The other eight lack complete load records and remain in the archive.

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

The [bare-bar viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/) covers 13,793 optical frames and 343 groups across the initial baseline, loading, peak hold, unloading and end of the test. The measured peak load was 149.734 kN.

1. **Fibre strain viewer** shows a single frame at 3,343 fibre positions. Select the loading branch under **Playback range** and click the load curve. **Raw frame CSV** exports that frame.
2. **Time, load and strain** shows how each group is matched to the testing-machine record and which readings are removed as outliers.
3. **Mirror-averaged strain** aligns the two fibre runs. Under **Show alignment**, choose **Reverse and align DFOSb**, then **Average both sides**. **Profile CSV** exports both aligned traces and their mean axial strain in µε. This is the final result for the bare bar.

**Compare the two tests near 20 kN.** In step 3 of each viewer, enter 20 kN and select **Find**. BA1#1 on **Loading** selects group 36 (20.38 kN). RC1#1 on **Reloading to 80 kN** selects group 74 (20.83 kN). These are the nearest group means on the chosen branches. The tests have independent clocks and different loading histories, so record the actual loads and branches when comparing profiles.

[Load history](BA1-1/BA1-1_load.csv) · [Frame times](BA1-1/BA1-1_frames.csv) · [Group membership (CSV)](BA1-1/BA1-1_groups.csv) · [Processing notes](BA1-1/README.md)

## G83-2 viewer guide

The [G83-2 viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/) opens in **Strain gradient and bond stress** at 89.54 kN (group 285). Choose a recorded load and time under **Paper profiles (91)** or select **Browse the full test**. Use **Copy view link** to share a comparison.

- **Steps 1–3** trace the selected profile back to its raw fibre readings, synchronised load and mirror-averaged strain. The test contains 18,139 optical frames and 449 groups. Of these groups, 337 retain at least 21 readings on each side for stress calculation, including all 91 paper profiles. Check the largest gap between retained readings before interpreting a local peak.
- **Step 4** lets you change individual filters and derivative settings. Compare the result with the dashed curve calculated using the paper settings. **Reset to paper settings** restores the reference.
- **[Step 5 · Sensitivity analysis](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/#sensitivity-analysis)** uses a fixed reference from the paper. The **Profile comparisons** tab tests three changes separately. It removes final stress smoothing, raises both low-pass cutoffs to 20% of spatial Nyquist, or uses a 15-point quadratic derivative. The other three tabs use the [same parameter ranges as RC1#1](#rc11-sensitivity-analysis).

**Example at 89.54 kN.** In **Profile comparisons**, select **Cutoff at 20% of Nyquist**. The peak absolute stress changes from 10.275 to 10.385 MPa, yet the largest pointwise difference is 2.238 MPa. Inspect the stress and difference plots together to locate that change along the bar.

**Sensitivity CSV** exports the selected group and tab. **Download plotted profiles** exports the displayed stress curves and pointwise differences. The [G83-2 results (ZIP)](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/G83-2-sensitivity.zip) contain 14,828 comparisons across 337 groups. Each group has 44 rows covering 41 distinct settings. Nine groups lack complete loads, leaving 328 groups for the load plots.

[Paper profiles (CSV)](G83-2/Fig4b_G83-2.csv) · [Processing settings](G83-2/G83-2.json) · [G83-2 methods and numerical checks](G83-2/README.md)

## G111-2 viewer guide

The [G111-2 viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/) opens in step 4 at **89.89 kN** (group 285). Choose one of the **91 paper profiles** or browse the full test. Steps 1–3 trace 18,196 optical frames through load matching and mirror averaging. The peak measured load was 119.673 kN.

[Step 5 · Sensitivity analysis](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/#sensitivity-analysis) covers all 450 groups. The load plots include the 436 groups with complete load records. Under **Profile comparisons**, raise both cutoffs to 20% of spatial Nyquist. At 89.89 kN the peak absolute stress changes from 10.543 to 10.747 MPa. The largest pointwise change is 1.121 MPa.

[Paper profiles (CSV)](G111-2/Fig4b_G111-2.csv) · [Processing settings](G111-2/G111-2.json) · [19,800 comparisons (ZIP)](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/G111-2-sensitivity.zip) · [Methods and numerical checks](G111-2/README.md)

## G111-3 viewer guide

The [G111-3 viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-3/) opens in step 4 at **89.86 kN** (group 303). Choose one of the **89 paper profiles** or browse the full test. Steps 1–3 trace 18,672 optical frames through load matching and mirror averaging. The peak measured load was 120.615 kN.

[Step 5 · Sensitivity analysis](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-3/#sensitivity-analysis) covers all 462 groups. The load plots include the 444 groups with complete load records. Under **Profile comparisons**, raise both cutoffs to 20% of spatial Nyquist. At 89.86 kN the peak absolute stress changes from 10.699 to 11.461 MPa. The largest pointwise change is 2.325 MPa.

[Paper profiles (CSV)](G111-3/Fig4b_G111-3.csv) · [Processing settings](G111-3/G111-3.json) · [20,328 comparisons (ZIP)](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-3/G111-3-sensitivity.zip) · [Methods and numerical checks](G111-3/README.md)

## Interpreting parameter sensitivity

In each reinforced concrete viewer, step 5 starts from the paired strain in step 3. Changes in step 4 leave the sensitivity reference unchanged. Select a point on an error plot or a row in the zero-position chart to inspect a particular group and setting. Each results archive includes group metadata, comparison tables and zero positions. Compare both the height and the position of each bond stress peak. A change in peak height affects a claim about its magnitude. A claim about where load transfer is concentrated depends on whether the same region stands out across settings.

The distinction between finding a discrepancy and judging its effect on a conclusion also arises in discussions of research assessment. See [Wilcox’s report on error detection in clinical research](https://www.science.org/content/article/scienceadviser-clinical-research-ai-tops-scientists-spotting-mistakes) (*ScienceAdviser*, 10 November 2026) and [Porsdam Mann et al. on the role of expert judgement in AI-assisted peer review](https://doi.org/10.1016/j.patter.2026.101751) (*Patterns*, 2026, 101751).
