# BharatGeo: Storefront Extraction

Turns geo-tagged Indian street photos into structured business data using OCR, vision-language models, Pydantic validation and GPS-based photo merging.

## Pipeline

1. **GPS label OCR:** Tesseract reads latitude, longitude, PIN code and Plus Code from the photo's GPS overlay.
2. **Signboard extraction:** Gemini reads the full photo plus three zoomed strips, so small signs are readable.
3. **Validation:** every response is checked against a Pydantic schema.
4. **Candidate matching:** photos taken within 12 m of each other are paired.
5. **Building check:** Gemini decides whether each pair shows the same building.
6. **Merging:** photos are grouped only when every cross-pair is confirmed with medium or high confidence.
7. **Output:** merged records are saved as JSON, with a summary picture for each group.

## What gets extracted

- Shop names (English and local script)
- Building name and business category
- Phone numbers
- GPS coordinates, PIN code, Plus Code and timestamp
- Flags for third-party ads, clipped signs and missing signboards

## Notebooks

| Notebook | Purpose |
|---|---|
| `BharatGeo2.ipynb` | Main pipeline using the Gemini API |
| `Qwen3VL_test.ipynb` | Test setup for the open Qwen3-VL model, using the same schema and prompt |

## Tech stack

Python, Google Gemini, Qwen3-VL, Hugging Face Transformers, Tesseract, Pydantic, pyproj, pandas, Matplotlib, Google Colab

## How to run

1. Open `BharatGeo2.ipynb` in Google Colab.
2. Add your Gemini API key as a Colab secret named `GEMINI_API_KEY`.
3. Run the cells in order and upload your geo-tagged photos when asked.

For `Qwen3VL_test.ipynb`, select a T4 GPU runtime. It needs no API key.

## Data and privacy

Photos and extracted output are not included in this repository.

## Author

Rishita Choudhury
