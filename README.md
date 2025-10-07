# Printification

> This is currently a work in progress


Detect if it’s an image (JPG, PNG, maybe later PSD)

Check color mode → convert RGB → CMYK

Check resolution → resample to 300 PPI if needed

Save as TIFF in your “Ready for Print” folder

Log/report what changed

We can use:

Pillow (PIL) for image processing

watchdog for monitoring the folder

Optional: tqdm for a nice progress display

## Setup
1. Clone this repo
2. Create a virtual enviroment:
    `python -m venv venv`
    `source venv/bin/activate # mac/linux`
    `venv\Scripts\activate # windows`
3. Install Dependencies:
    `pip install -r requirements.txt`

## Run 
Drop files in `assets/incoming/` and run:
    `python src/main.py`

## Future Goals
- Add vector support (AI, PDF, EPS, SVG)
- Add report generation
- Add GUI for drag-and-drop
