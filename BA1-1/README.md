# BA1#1 · Bare-bar tensile test

[Open the interactive viewer](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/) · [Return to RC1#1](../)

Section 2.1 pairs the reinforced concrete tie RC1#1 with the same steel bar tested after the concrete was removed. The two tests have independent clocks and loading histories. Match observations by load and loading branch when comparing them.

## Test record

The fibre record contains 13,793 frames at 3,343 positions from 0 to 441.603 s. The load record contains 4,356 readings from 3.871 to 439.371 s and reaches 149.734 kN at 219.971 s. Times are relative to the first optical frame. The raw record retains transients, negative readings and gaps. Grey shading marks times covered by only one instrument. Loads outside the measured interval are left blank.

| Stage | Optical frames | Processed groups |
| --- | ---: | ---: |
| Initial baseline | 121 | 3 |
| Loading | 6,778 | 169 |
| Peak hold | 599 | 14 |
| Unloading | 5,594 | 140 |
| End of test | 701 | 17 |
| Total | 13,793 | 343 |

## Reading the four steps

1. Inspect individual fibre strain profiles. Click the load history or enter a frame number. Download the selected raw frame as CSV.
2. Follow the time alignment, grouping and removal of outliers. The load clock correction is 3623.399 s. Every fifth frame enters processing. The target group sizes are eight sampled frames and four adjacent positions.
3. Compare the two faces of the bar. The viewer reverses the return fibre and averages the aligned profiles.
4. Inspect the strain gradient and its sensitivity to the filters. For comparison with RC1#1 the viewer multiplies the gradient in µε/m by 0.001 using a nominal diameter of 20 mm and a steel modulus of 200 GPa. The result is **apparent stress** in MPa. No concrete surrounds the bar in this test, so this quantity cannot be interpreted as physical steel–concrete bond stress.

The settings are demonstration values. The profile CSV in steps 2–4 includes the aligned strains, gradient, apparent stress and active settings.

The browser calculations were checked against Python for all 343 groups under three filter and derivative settings. The largest absolute difference in apparent stress was below 5 × 10⁻¹⁰ MPa.

## Files

- [Processing and alignment parameters](BA1-1_parameters.json)
- [Measured load history](BA1-1_load.csv)
- [Optical frame times](BA1-1_frames.csv)
- [Group membership and mean loads](BA1-1_groups.csv). Frame numbers start at 1.
- [Measurement blocks](measurements/). Each block contains up to 256 frames. The viewer decodes the original strain values at 0.1 µε resolution and preserves missing values. Fibre coordinates are embedded in [index.html](index.html).

For offline use, keep the measurements directory next to index.html and open the HTML file in a current browser.
