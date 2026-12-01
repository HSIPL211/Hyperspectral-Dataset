# HSIPL Hyperspectral Image Collection

This collection brings together hyperspectral images from the Hyperspectral Signal and Image Processing Laboratory (HSIPL) at National Yunlin University of Science and Technology. Each image is a three-dimensional cube. A single band gives a grayscale image of the scene, while the values across all bands at one pixel form its spectrum.

## File format

Each ENVI image has two files. The **`.hdr` file** is a plain-text header that describes how to read the image, including its height (`lines`), width (`samples`), number of bands (`bands`), numeric data type, interleave, and byte order. The **`.raw` file** contains the binary image values. Keep both files in the same directory and match the full filename before the extension, including `_RT` when present.

| Header | Image data | ENVI data type | Storage per value |
| --- | --- | --- | --- |
| `2.hdr` | `2.raw` | `12` — 16-bit unsigned integer (`uint16`) | 2 bytes |
| `2_RT.hdr` | `2_RT.raw` | `4` — 32-bit floating point (`float32`) | 4 bytes |

In this example, both headers describe **1,894 rows × 1,024 columns × 224 bands** in band-interleaved-by-line (BIL) order. The only header field that differs is `data type`. The `_RT` file uses floating-point storage. Its calibration status is unconfirmed, so check the processing record before interpreting its values as reflectance.

Use the `wavelength` and `wavelength units` fields to label spectra when available. For the two example headers, use band indices until a wavelength table is available.

## Dark and white reference files

Some acquisition folders also contain reference files such as `1-Ref-Dark.dat` and `1-Ref-White.dat`. A dark reference measures the detector signal with light blocked. A white reference measures the response to an illuminated white target. Check the acquisition record to identify which images share a reference pair before using it for calibration.

## Read a pixel spectrum in Python

Install GDAL and NumPy in your conda environment.

```bash
conda install -c conda-forge gdal numpy
```

Run this example from the directory containing `2.raw` and `2.hdr`. GDAL opens the binary file and reads its matching header automatically.

```python
from osgeo import gdal

gdal.UseExceptions()
image = gdal.Open("2.raw", gdal.GA_ReadOnly)
height, width = image.RasterYSize, image.RasterXSize
print((height, width, image.RasterCount))  # (1894, 1024, 224)

# Read all bands at the center pixel. GDAL takes the column offset first.
row, col = height // 2, width // 2
spectrum = image.ReadAsArray(xoff=col, yoff=row, xsize=1, ysize=1).reshape(-1)
print(spectrum.shape, spectrum.dtype)  # (224,) uint16
```

The example reads one spectrum without loading the entire cube into memory. To inspect the floating-point version, open `2_RT.raw` with `2_RT.hdr` in the same directory.
