# TY XMCD Moment and Error Calculation

A Jupyter notebook for processing synchrotron X-ray Magnetic Circular Dichroism (XMCD) data and extracting spin and orbital magnetic moments using the XMCD sum rules.

---

## Overview

This notebook processes raw total electron yield (TY) XAS data measured with circularly polarized X-rays and opposite magnetic field polarities (M+ / M−). It performs background subtraction, XMCD calculation, sum rule integration, and full error propagation to yield spin (m_s), orbital (m_o), and total (m_total) magnetic moments in units of μB/atom.

Supported elements: **Fe, Co, Ni, Mn, Cr** (L-edge detection by photon energy range)

---

## Workflow

1. **Load raw data** — reads `.TXT` files from ALS beamtime, splits into positive/negative field polarities
2. **Plot raw TY spectra** — visual inspection of all scans in a grid layout
3. **Automatic background subtraction** — spline fit using auto-detected pre-edge, inter-peak valley, and post-edge regions; constrained so background never exceeds the raw signal
4. **XMCD and XAS calculation** — corrected for beam polarization and incidence angle
5. **Scan selection** — visualize per-scan area reproducibility and exclude outliers by index
6. **Averaging** — computes mean XMCD and XAS with pointwise SEM shaded band
7. **Sum rule integration** — integrates L3 (area A) and L2 (area B) XMCD regions and the total XAS area using Simpson's rule
8. **Error propagation** — empirical scan-to-scan SEM on integrated areas combined with N_h uncertainty in quadrature
9. **Export results** — saves averaged spectra and moments table to `.xlsx`

---

## Requirements

```
numpy
scipy
pandas
matplotlib
```

Install with:
```bash
pip install numpy scipy pandas matplotlib
```

---

## Usage

1. Set the glob path in the second cell to point to your `.TXT` data files:
   ```python
   file_list = glob('path/to/your/data/*.TXT')
   ```

2. Set the beam polarization and incidence angle:
   ```python
   polarization = 0.65
   cos_theta = math.cos(math.pi / 4)  # 45° incidence
   ```

3. Run all cells in order. When prompted, enter the measurement temperature and sample ID.

4. After the outlier inspection plot, update `skip_indices` with any scan indices to exclude:
   ```python
   skip_indices = [3, 5]  # example: exclude scans 3 and 5
   ```

5. Results are saved as two `.xlsx` files:
   - `{sample_id}_{element}_{T}K_XMCD.xlsx` — averaged spectra with SEM
   - `{sample_id}_{element}_{T}K_moments.xlsx` — spin, orbital, and total moments with errors

---

## Output

| Quantity | Symbol | Unit |
|---|---|---|
| Spin moment | m_s | μB/atom |
| Orbital moment | m_o | μB/atom |
| Total moment | m_total | μB/atom |
| Orbital-to-spin ratio | m_o/m_s | — |

Errors are reported as absolute uncertainty, relative uncertainty (%), and significance in σ.

---

## Error Propagation Notes

- **Empirical SEM**: computed from the standard deviation of per-scan integrated areas (A, B, XAS), divided by √n. This naturally captures background subtraction variability, integration sensitivity, beam fluctuations, and detector noise without double-counting.
- **N_h uncertainty**: 10% relative uncertainty applied to the effective number of d-holes for all elements.
- **Intensity monitor noise** is embedded in the empirical SEM and is not added separately.
- For single-scan data, fallback uncertainties of 10% (Fe, Co, Ni) or 40% (Mn, Cr) are applied.

---

## Integration Ranges (eV)

| Element | L3 (area A) | L2 (area B) |
|---------|-------------|-------------|
| Fe      | 700 – 717   | 717 – 725   |
| Co      | 775 – 789   | 790 – 805   |
| Mn      | 637 – 650   | 650 – 660   |
| Ni      | 849.5 – 860 | 870 – 880   |
| Cr      | 573 – 579   | 579 – 600   |

---

## Data Format

Input files are tab-separated `.TXT` files with a 10-row header. Expected columns:

- `Energy` — photon energy (eV)
- `LY` — luminescence yield (total electron yield signal)
- `I0 ES` — incident flux monitor
- `Magnet Field` — applied field direction (positive / negative)
- `Temp B` — sample temperature (K)

TY is computed as: `TY = −ln(LY / I0_ES)`

---

## Citation / Data Source

Data collected at the Advanced Light Source (ALS), beamtime `20240618_ALS_MPEA_Beamtime`.
