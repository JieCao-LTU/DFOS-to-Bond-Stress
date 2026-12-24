# G111-2 · From steel strain to bond stress

[Open the interactive viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/) · [Paper profiles](Fig4b_G111-2.csv) · [Processing parameters](G111-2.json)

This interactive supplement shows how processing choices affect the bond stress profiles for specimen G111-2. For offline use, keep the `measurements` folder next to `index.html` and open the HTML file in a current browser.

## Compare parameter choices

The viewer opens at the 89.89 kN profile. Select any of the 91 profiles reported in the paper by load and time. In step 4, change one setting at a time. The dashed curve shows the paper settings on the same measurements. The readout reports the peak absolute stress and the largest pointwise change along the bar. These differences describe sensitivity to processing. They do not establish an optimal setting or a measurement uncertainty.

For example, turn off **Filter calculated stress** to see how final smoothing changes the peaks. Restore the paper settings, then change the cutoff from 10% to 20% of Nyquist. A higher cutoff retains more short-wavelength variation. Increasing the derivative window fits the local slope over a longer distance and can smooth narrow features. Inspect both the middle and the ends of the bar.

Use **Reset to paper settings** to restore the reference. **Copy view link** saves the selected observation, step, filter settings, overlay choice and inspection position in the URL. Share links from the online viewer. A local file link works only on a computer with the same path. The profile CSV includes the active settings, reference stress and pointwise differences.

## Sensitivity analysis

[Open step 5 at 89.89 kN](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/#sensitivity-analysis) · [Download the comparison tables](G111-2-sensitivity.zip)

Step 5 uses the paired strain from step 3 and a fixed reference. Settings in step 4 remain independent. Choose a paper profile or a group in the full test. Select an error-plot point or a zero-position row to inspect that comparison.

| Change at 89.89 kN (group 285) | Peak absolute stress (MPa) | Largest absolute pointwise difference (MPa) | RMSE (MPa) |
| --- | ---: | ---: | ---: |
| Paper settings | 10.543 | 0.000 | 0.0000 |
| Omit final stress smoothing | 10.796 | 0.670 | 0.2432 |
| Raise both low-pass cutoffs to 20% of spatial Nyquist | 10.747 | 1.121 | 0.3203 |
| Use a 15-point quadratic derivative | 10.202 | 0.632 | 0.2238 |

Raising the two cutoffs to 20% changes the peak magnitude by 0.204 MPa. The largest pointwise change is 1.121 MPa. Use the linked plots to locate that difference along the bar.

| Parameter family | Values tested | Reference |
| --- | --- | --- |
| Savitzky–Golay derivative | 5, 7, 9, 11 or 13 points and degree 2 or 3 | 7 points, degree 2 |
| Moving average | 5, 7, 9, 11 or 13 points and edge weight 0.6, 0.7 or 0.8 | 9 points, weight 0.7 |
| Butterworth low-pass | 5%, 7.5%, 10%, 12.5% or 15% of spatial Nyquist and order 3, 4 or 5 | 10%, order 4 |

For a given group, RMSE is the root mean square of pointwise stress differences along the bar. Relative RMSE divides RMSE by the mean absolute reference stress and expresses the ratio as a percentage. A small denominator can magnify the relative difference. The plots compare groups within one loading stage.

The analysis identifies exact zeros and linearly interpolates sign changes. Runs of at least 20 consecutive points within ±0.3 MPa contribute only the two endpoints. The closest pairs within 30 mm are matched first, one to one. Unmatched and additional positions appear separately. A zero in bond stress alone cannot establish zero slip.

All 450 groups have at least 21 retained readings per side, including the 91 paper profiles. The load plots show 436 groups. The other 14 lack complete load data. The ZIP contains group metadata, 19,800 comparisons and matched positions. Each group has 44 rows, including a reference for each of the four tabs, giving 41 distinct settings. The **Sensitivity CSV** button exports the selected group and tab. **Download plotted profiles** exports the stress curves and pointwise differences.

## Follow the measurements

1. **Fibre strain viewer** shows all 18,196 optical frames, each with 3,363 positions. The selected frame uses the full finite strain range. The optional stage map combines all frames in the highlighted interval and enlarges the central strain range. Missing readings remain blank.
2. **Time, load and strain** synchronises the load record and displays grouped measurements before and after outlier removal. Click the load history to choose a time. Use the stage menu to distinguish loading and unloading at similar loads.
3. **Mirror-averaged strain** aligns the two sides. Review both traces before interpreting local gradients. Linear interpolation can bridge missing readings.
4. **Strain gradient and bond stress** links the three plots by bar position. Select an entire stage to overlay its profiles or inspect a single group.

The profile selector identifies the 91 paper profiles within the 450 groups. The other groups provide context. Even when a group meets the minimum point count, interpolation can bridge large gaps. Inspect the reported largest spacing and the original readings. The elastic conversion can be unreliable after yielding.

## Processing settings used in the paper

Subtract 3,632.1067197 s from the machine clock. Relative to the first optical frame, strain was recorded from 0 to 582.582 s and load from 9.590–573.890 s. The measured peak load was 119.673 kN. The viewer leaves loads outside the measured interval blank.

At 31.25 Hz, every fifth frame enters processing. Each ramp includes five seconds of context on either side where available. Near 80 kN the windows overlap. The loading window retains its full context and the next interval starts at its end. The remaining intervals are grouped separately. Groups average approximately eight retained frames and four adjacent positions, distributing remainders across groups. The historical spatial slice omits the final two fibre positions. The nominal processed interval and pitch are 1.28 s and 2.6 mm.

The accepted strain range is −200 to 3,500 µε. A 33-point moving neighbourhood rejects values more than three robust standard deviations from the local median. The scale is 1.4826 times the median absolute deviation, with a standard-deviation fallback. Processing proceeds from left to right. The original intermediate export rounded positions and retained strains to six decimal places.

The two fibre intervals are 0.252–1.197 m and 1.325–2.270 m. Each side is interpolated between its outer retained positions to the smaller point count. The second side is reversed before averaging. Position starts at the first retained point on side A.

| Operation | Paper setting |
| --- | --- |
| Moving average | 9 points with equal weights in full windows. In truncated windows the endpoint has weight 1 and other points have weight 0.7. |
| Butterworth low-pass | Fourth order, forward and backward, cutoff 0.10 of spatial Nyquist |
| Savitzky–Golay derivative | 7 points, degree 2, mean spatial increment |
| Stress conversion | Steel modulus 200 GPa and nominal diameter 20 mm. Multiply the gradient in µε/m by 0.001 for MPa. |
| Final stress smoothing | Repeat the moving average and low-pass filter in the same order |

Positive stress corresponds to increasing strain along the bar. No absolute value is taken in the profiles.

## Numerical checks

The [profile CSV](Fig4b_G111-2.csv) contains all five columns of the Fig4b_G111-2 source sheet. We matched the 91 profiles using their positions and strain values, then checked the load labels. Across 32,615 positions, the maximum absolute differences were 1.091e-11 µε for mirror-averaged strain, 4.006e-10 µε for filtered strain and 6.458e-12 MPa for final bond stress.

All 72 compressed blocks reproduced the original optical readings and missing values. Independent SciPy calculations checked peak absolute stress, maximum pointwise difference and RMSE for all 19,800 comparisons. The largest difference in these metrics was below 1 × 10⁻⁷ MPa.
