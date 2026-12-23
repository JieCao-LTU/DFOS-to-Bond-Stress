# G83-2 · From steel strain to bond stress

[Open the interactive viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/) · [Paper profiles](Fig4b_G83-2.csv) · [Processing parameters](G83-2.json)

This interactive supplement shows how processing choices affect the bond stress profiles for specimen G83-2. For offline use, keep the `measurements` folder next to `index.html` and open the HTML file in a current browser.

## Compare parameter choices

The viewer opens at the 89.54 kN profile. Select any of the 91 profiles reported in the paper by load and time. In step 4, change one setting at a time. The dashed curve shows the paper settings on the same measurements. The readout reports the peak absolute stress and the largest pointwise change along the bar. These differences describe sensitivity to processing. They do not establish an optimal setting or a measurement uncertainty.

For example, turn off **Filter calculated stress** to see how final smoothing changes the peaks. Restore the paper settings, then change the cutoff from 10% to 20% of Nyquist. A higher cutoff retains more short-wavelength variation. Increasing the derivative window fits the local slope over a longer distance and can smooth narrow features. Inspect both the middle and the ends of the bar.

Use **Reset to paper settings** to restore the reference. **Copy view link** saves the selected observation, step, filter settings, overlay choice and inspection position in the URL. Share links from the online viewer. A local file link works only on a computer with the same path. The profile CSV includes the active settings, reference stress and pointwise differences.

## Sensitivity analysis

[Open step 5 at 89.54 kN](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/#sensitivity-analysis) · [Download the comparison tables](G83-2-sensitivity.zip)

Step 5 uses the paired strain from step 3 and a fixed reference. Settings in step 4 remain independent. Choose a paper profile or a group in the full test. Select an error-plot point or a zero-position row to inspect that comparison.

| Change at 89.54 kN (group 285) | Peak absolute stress (MPa) | Largest absolute pointwise difference (MPa) | RMSE (MPa) |
| --- | ---: | ---: | ---: |
| Paper settings | 10.275 | 0 | 0 |
| Omit final stress smoothing | 10.572 | 0.790 | 0.3004 |
| Raise both low-pass cutoffs to 20% of spatial Nyquist | 10.385 | 2.238 | 0.3223 |
| Use a 15-point quadratic derivative | 10.129 | 0.612 | 0.2551 |

The largest pointwise difference in these comparisons occurs near the end of the bar when both cutoffs increase. A change in the peak magnitude alone can miss this local effect. The two linked plots show stress and its pointwise difference from the reference.

| Parameter family | Values tested | Reference |
| --- | --- | --- |
| Savitzky–Golay derivative | 5, 7, 9, 11 or 13 points and degree 2 or 3 | 7 points, degree 2 |
| Moving average | 5, 7, 9, 11 or 13 points and edge weight 0.6, 0.7 or 0.8 | 9 points, weight 0.7 |
| Butterworth low-pass | 5%, 7.5%, 10%, 12.5% or 15% of spatial Nyquist and order 3, 4 or 5 | 10%, order 4 |

For a given group, RMSE is the root mean square of pointwise stress differences along the bar. Relative RMSE divides RMSE by the mean absolute reference stress and expresses the ratio as a percentage. A small denominator can magnify the relative difference. The plots compare groups within one loading stage.

The analysis identifies exact zeros and linearly interpolates sign changes. Runs of at least 20 consecutive points within ±0.3 MPa contribute only the two endpoints. The closest pairs within 30 mm are matched first, one to one. Unmatched and additional positions appear separately. A zero in bond stress alone cannot establish zero slip.

Of the 449 groups, 337 retain at least 21 readings on each side, including all 91 paper profiles. Nine of these groups lack complete load data and are omitted from load plots. The ZIP contains group metadata, 14,828 comparisons and matched positions. Each group has 44 rows, including a reference for each of the four tabs, giving 41 distinct settings. The **Sensitivity CSV** button exports the selected group and tab. **Download plotted profiles** exports the stress curves and pointwise differences.

## Follow the measurements

1. **Fibre strain viewer** shows all 18,139 optical frames, each with 3,359 positions. The selected frame uses the full finite strain range. The optional stage map combines all frames in the highlighted interval and enlarges the central strain range. Missing readings remain blank.
2. **Time, load and strain** synchronises the load record and displays grouped measurements before and after outlier removal. Click the load history to choose a time. Use the stage menu to distinguish loading and unloading at similar loads.
3. **Mirror-averaged strain** aligns the two sides. Review both traces before interpreting local gradients. Linear interpolation can bridge missing readings.
4. **Strain gradient and bond stress** links the three plots by bar position. Select an entire stage to overlay its profiles or inspect a single group.

The full record contains 449 groups. The profile selector identifies the 91 groups reported in the paper. Other groups provide context. Optical data become sparse late in the test. The viewer requires at least 21 retained points per side for the full range of derivative windows, so it displays derived profiles for 337 groups. This display rule does not guarantee spatial coverage. Inspect the reported largest spacing and the original readings. The elastic conversion can be unreliable after yielding.

## Processing settings used in the paper

The machine clock is corrected by subtracting 3,632.097661 s. The optical record spans 0–580.757 s and the load record spans 10.548–695.448 s relative to the first optical frame. The measured peak load is 119.772 kN. The viewer leaves loads outside the measured interval blank. The original calculation assigned the first machine reading to two early samples in the group at 10.934 s. Its figure label is 0.10 kN. The measured group mean is unavailable in the viewer.

At 31.25 Hz, every fifth frame enters processing. The six main ramps include five seconds of context on each side. The remaining intervals are grouped separately. Groups average approximately eight retained frames and four adjacent positions, distributing remainders across groups. The historical spatial slice omits the final two fibre positions. The nominal processed interval and pitch are 1.28 s and 2.6 mm.

The accepted strain range is −200 to 3,500 µε. A 33-point moving neighbourhood rejects values more than three robust standard deviations from the local median. The scale is 1.4826 times the median absolute deviation, with a standard-deviation fallback. Processing proceeds from left to right. The original intermediate export rounded positions and retained strains to six decimal places.

The two fibre intervals are 0.216–1.166 m and 1.304–2.254 m. Each side is interpolated between its outer retained positions to the smaller point count. The second side is reversed before averaging. Position starts at the first retained point on side A.

| Operation | Paper setting |
| --- | --- |
| Moving average | 9 points with equal weights in full windows. In truncated windows the endpoint has weight 1 and other points have weight 0.7. |
| Butterworth low-pass | Fourth order, forward and backward, cutoff 0.10 of spatial Nyquist |
| Savitzky–Golay derivative | 7 points, degree 2, mean spatial increment |
| Stress conversion | Steel modulus 200 GPa and nominal diameter 20 mm. Multiply the gradient in µε/m by 0.001 for MPa. |
| Final stress smoothing | Repeat the moving average and low-pass filter in the same order |

Positive stress corresponds to increasing strain along the bar. No absolute value is taken in the profiles.

## Numerical checks

The [profile CSV](Fig4b_G83-2.csv) contains the five columns of the G83-2 source sheet. Matching used positions and strain profiles in addition to the rounded load labels. Across all 32,852 positions, the maximum absolute differences from the source sheet were below 1.5 × 10⁻¹¹ µε for mirror-averaged strain, 4.0 × 10⁻¹⁰ µε for filtered strain and 6.7 × 10⁻¹² MPa for final stress.

All 71 compressed measurement blocks decoded to the original optical values and missing readings. Independent SciPy calculations checked the filtering and derivative for all 337 displayed groups under the paper settings and a second parameter combination. The largest absolute stress difference was below 3.4 × 10⁻¹¹ MPa.

