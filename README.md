# roman_grism_example

Find where a source's spectrum falls in a Roman WFI grism exposure, and draw a box around it.

Given a sky position (RA, Dec) and an L2 grism exposure, `roman_grism_example.ipynb`:

1. reads the detector, the optical element and the pointing from the exposure;
2. computes the source's undispersed position and its order-1 and order-0 traces with the in-flight optical model, including the per-detector distortion;
3. prints the box around each trace in detector pixels;
4. plots the order-1 region of the exposure, with the boxes, the traces and wavelength marks every 0.1 µm.

## Installation

You need conda, mamba or micromamba.

```
git clone https://github.com/ivastar/roman_grism_example.git
cd roman_grism_example
conda env create -f environment.yml
conda activate roman-grism-example
jupyter lab roman_grism_example.ipynb
```

The environment installs:

- [`roman_disperser`](https://github.com/roman-grs-pit/roman_disperser) from the `feat/chip-distortion` branch of [ivastar/roman_disperser](https://github.com/ivastar/roman_disperser/tree/feat/chip-distortion), for the traces. That branch reads the per-detector distortion of the in-flight optical model.
- [`roman_gdps_optical_model`](https://github.com/RomanSpaceTelescope/GDPS_optical_model), for the in-flight optical model file and the WFI_CEN pointing calculation.
- `roman_datamodels`, for reading the exposure.
- jax 0.11 from conda-forge. PyPI has no jaxlib 0.11 builds for Intel Macs.

No other setup is needed. The example doesn't use the `roman_disperser` reference data (PSFs, sensitivities), so you don't need to set `ROMAN_DISPERSER_DATA`.

## Data

You need an L2 grism exposure: a `*_grism_cal.asdf` file for one detector. The data aren't included in this repository; download them from [MAST](https://mast.stsci.edu).

## Usage

Edit the inputs at the top of the first code cell:

| Input | Meaning |
|---|---|
| `RA`, `DEC` | the source position [deg] |
| `EXPOSURE` | path to the `*_grism_cal.asdf` file |
| `OFFSETS` | measured offsets of the traces from the model, per order, as `(dx, dy)` [px]; zero by default |
| `PAD` | margin around each trace for its box [px] |

Then run all cells. The optical model is the latest grism model shipped with `roman_gdps_optical_model`, chosen from the exposure's optical element.

Pixel positions are 1-indexed, like FITS pixels: pixel `(x, y)` is `data[y - 1, x - 1]`. The grism disperses along the detector's y axis, so the plot puts y horizontally.

## Notes

- **Pointing.** The optical model is defined relative to the WFI_CEN aperture.
  - If the exposure targeted WFI_CEN, the notebook uses the pointing the processing pipeline recorded for it.
  - If it targeted another aperture (e.g. `WFI03_FULL`), as some calibration programs do, the WFI_CEN pointing is computed from the telescope attitude with `roman_gdps_optical_model.calc_pointing.wfi_cen_pointing`.
- **Prism.** Only the grism is supported for now. `roman_gdps_optical_model` ships no prism model yet, so a prism exposure stops with a "no prism optical model" error.
- **Off the detector.** A trace that falls entirely off the detector is marked "off the detector". Boxes aren't clipped to the detector, so a trace that runs off the edge gets a box extending past it (e.g. a negative y).

## Credits

- Optical model and pointing calculation: [GDPS_optical_model](https://github.com/RomanSpaceTelescope/GDPS_optical_model) (Vihang Mehta, SSC/IPAC).
- Traces: [roman_disperser](https://github.com/roman-grs-pit/roman_disperser) (Roman GRS PIT).

BSD 3-Clause licence; see `LICENSE`.
