# G111-2 · From steel strain to bond stress

[Open the interactive viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G111-2/) · [Paper profiles](Fig4b_G111-2.csv) · [Processing parameters](G111-2.json)

The viewer traces the tensile test of G111-2 from raw fibre strain to local bond stress. For offline use, keep the `measurements` folder next to `index.html` and open the HTML file in a current browser.

## Explore a profile

The viewer opens at the 89.89 kN profile. Select any of the 91 profiles reported in the paper by load and time. In step 4, adjust the processing settings and compare the resulting bond stress with the dashed reference curve.

Use **Reset to paper settings** to restore the reference. **Copy view link** saves the selected observation, step, filter settings, overlay choice and inspection position in the URL. Share links from the online viewer. A local file link works only on a computer with the same path. The profile CSV includes the active settings, reference stress and pointwise differences.

## Follow the measurements

1. **Fibre strain viewer** shows all 18,196 optical frames, each with 3,363 positions. The selected frame uses the full finite strain range. The optional stage map combines all frames in the highlighted interval and enlarges the central strain range. Missing readings remain blank.
2. **Time, load and strain** synchronises the load record and displays grouped measurements before and after outlier removal. Click the load history to choose a time. Use the stage menu to distinguish loading and unloading at similar loads.
3. **Mirror-averaged strain** aligns the two sides. Review both traces before interpreting local gradients. Linear interpolation can bridge missing readings.
4. **Strain gradient and bond stress** links the three plots by bar position. Select an entire stage to overlay its profiles or inspect a single group.
5. **Sensitivity analysis** shows how processing choices affect bond stress peaks and zero crossings for the selected group. Expand **Calculation details** for the method.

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

All 72 compressed blocks reproduced the original optical readings and missing values. Independent SciPy calculations confirmed the sensitivity metrics to within 1 × 10⁻⁷ MPa.
