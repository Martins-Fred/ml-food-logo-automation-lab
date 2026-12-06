# Food Logo Automation Lab

A beginner-friendly Python project for exploring repeatable image generation
and file automation with imaginary food brands. The program draws simple logos
with Pillow and saves a PNG, a thumbnail, and a JSON manifest.

This is a local, procedural demo—not a trained AI image model. Its small text
tokenizer is also a teaching example: it gives words and punctuation toy IDs
for the manifest, but those IDs do not create or influence the image.

## Set up

From the repository root, create and activate a virtual environment, then
install the dependency:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Create one logo

```powershell
python -m food_logo_lab --name "Sunny Spoon" --food tomato --style garden
```

The default output directory is `output/`. The command prints paths for the
logo PNG, thumbnail, and JSON manifest. Choose a style from `garden`,
`sunrise`, or `berry`; food examples include `tomato`, `coffee`, `bakery`, and
`pizza`.

## Create several logos

Edit `examples/brands.json`, then run:

```powershell
python -m food_logo_lab --batch examples/brands.json --output-dir output/brands
```

Each entry needs a `name` and `food`; `style` is optional and defaults to
`garden`.

## Learn by building

1. Run a command and inspect the generated image and JSON manifest.
2. Change a brand name and compare its `tokens`, `token_ids`, and vocabulary
   in the manifest.
3. Change a color in `food_logo_lab/generator.py` and generate the logo again.
4. Add a brand in `examples/brands.json` and try batch generation.

The drawing and image-resizing steps are repeatable Python code. A future
trained image model would be a separate project.

## Tests

Run the unit tests from the repository root:

```powershell
python -m unittest discover -s tests -v
```
