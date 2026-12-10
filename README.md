# From steel strain to bond stress

As automated evaluation becomes increasingly common in modern workflows, this page is structured to facilitate the verification of data reliability to bettter meet the needs of human and others. The reinforced concrete viewers trace the calculation of local bond stress from distributed fibre optic strain measurements. The bare-bar viewer shows how the strain readings from opposite sides of the extracted bar are aligned and averaged. Select a specimen below to explore the data and processing parameters for the corresponding manuscript.

| Specimen | Manuscript title | Interactive viewer |
| --- | --- | --- |
| **RC1#1** | 1. Crack-governed non-uniform bond behaviour in corroded reinforced concrete using distributed fibre optic sensing<br>2. True localization of bond characteristics and load transfer in corroded reinforced concrete | [Open RC1#1](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/) |
| **BA1#1** | 1. Crack-governed non-uniform bond behaviour in corroded reinforced concrete using distributed fibre optic sensing<br>2. True localization of bond characteristics and load transfer in corroded reinforced concrete | [Open BA1#1](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/BA1-1/) |
| **G83-2** | Electric current pathways in corrosion-induced deterioration of reinforced concrete | [Open G83-2](https://jiecao-ltu.github.io/DFOS-to-Bond-Stress/G83-2/) |

For **BA1#1**, see the [bare-bar data and processing notes](BA1-1/README.md). This is the bar extracted from RC1#1. Processing ends with the mirror-averaged axial strain profile.

For **G83-2**, see [the processing notes and numerical checks](G83-2/README.md). The viewer lets you compare filter settings for all 91 profiles reported in the paper.

## RC1#1 viewer guide

Interactive supplement to Section 2.1, *Experimental programme*.

Extract the complete folder and open [index.html](index.html) in a current browser. Keep the **measurements** folder beside the HTML file. The viewer reads small blocks of RC1#1 data as needed and runs offline. The same directory can be served as a static website.

### Explore the full test

The load curve stays visible in all four steps. Click anywhere on it to move to the nearest available observation. **Full loading history** spans all three cycles, including the holds and final unloading. The stage menu limits playback and load searches to one branch.

Use the slider, enter an observation number, or move one observation at a time with **−** and **+**. The step selector controls the playback increment. To compare equal nominal loads, choose a stage, enter the target in kN and select **Find**. The displayed value is the closest measurement or group mean in that range.

In steps 2–4, **Entire highlighted stage** overlays all processed groups in the green interval. Thin curves follow the time colour scale. Click one to move the orange marker and inspect that group. The bold curves, numerical readouts and CSV refer to the selected group. Choose **Selected group only** to hide the other curves. The display reports the number of raw frames and processed groups in each stage.

For example, reloading towards 80 kN spans 84.723–178.623 s and contains 2,932 optical frames. The 73 groups assigned to this stage each average eight sampled frames. In the mirror view, the point counts for A and B refer to positions along the fibre within one group.

1. **Fibre strain viewer** displays any of the 20,806 original optical frames at 3,343 fibre positions. The first chart automatically fits all finite readings of the selected frame. Missing readings appear as gaps and isolated readings as dots. The second chart enlarges the main strain range across the highlighted stage. Choose **Selected frame only** for a single plot. The raw CSV contains the selected frame.
2. **Time, load and strain** shows grouped profiles before and after outlier removal. Expand the synchronisation table to inspect the machine times, optical times and interpolated loads. Switching from an individual frame selects the nearest processed group.
3. **Mirror-averaged strain** crops DFOSa and DFOSb, interpolates them to a common point count, reverses DFOSb and averages the two sides. Linear interpolation can bridge gaps between retained measurements.
4. **Strain gradient and bond stress** displays linked profiles at the same bar position. Adjust the smoothing and derivative settings to compare against the demonstration defaults. The profile CSV in steps 2–4 includes the paired strains, intermediate results, stress and active settings.

### Time coverage and grouping

The raw stage plot includes every frame before sampling or filtering. It groups readings into 1,200 position bins by 420 strain bins. Colour indicates the mean recording time of readings in each occupied bin. The enlargement uses the 0.1st and 99.9th percentiles with a margin. The dark line, cursor values and download correspond to the individual frame. Use the timeline or frame number to inspect a different frame.

| Record | Coverage relative to the first optical frame |
| --- | --- |
| Optical strain | 0–666.151 s |
| Applied load | 10.323–675.023 s, 6,648 readings |
| Measured peak load | 149.727 kN at 463.323 s |

Grey bands mark times covered by only one instrument. Before the first load reading, strain remains available and load is blank. After the last optical frame, the curve shows the remaining load history and the viewer selects the final available optical observation.

Every fifth optical frame enters processing. The six main ramps retain five seconds of context on each side, consistent with the earlier example. The intervals between these windows and at the recording ends are grouped separately. All 4,161 sampled frames are used once across 515 groups. Eight groups include times before load recording began and have blank mean loads. Stage labels use group mean time. Brief fluctuations within the nominal holds near 30 and 80 kN remain visible in the measurements.

### Calculation and verification

For strain in microstrain and distance in metres, Eq. (3) gives the stress in MPa before final filtering by multiplying the spatial strain gradient by 0.001. This factor uses a steel modulus of 200 GPa and a nominal bar diameter of 20 mm. Positive stress corresponds to increasing strain along the bar axis. Each step includes expandable calculation details.

- The [parameter record](parameters/RC1-1_parameters.json) documents the alignment and demonstration settings. The viewer embeds a copy.
- The [20 kN examples](example_data/RC1-1_demo_20kN.csv) provide Python reference profiles for preloading, unloading from 30 kN and reloading towards 80 kN. The actual group means are approximately 20.40, 19.97 and 20.83 kN.
- The HTML contains the numerical routines, optical timestamps, load history, group membership and filter coefficients. Each measurement block stores up to 256 consecutive frames as losslessly compressed signed integers in tenths of a microstrain, with a separate missing-value code.

The browser calculations were compared point by point with the Python analysis for 515 groups under three parameter combinations. The largest absolute difference in final bond stress was below 5 × 10⁻¹⁰ MPa. Comparison with the source curves for Figs. 4(c) and 5(a) is pending. The reference controls use demonstration settings.

