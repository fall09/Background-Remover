# Background-Remover

A small Python script that removes the background from an image using [rembg](https://github.com/danielgatis/rembg).

## Requirements

- Python 3.11, 3.12 or 3.13

## Installation

```bash
git clone https://github.com/fall09/Background-Remover.git
cd Background-Remover
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install "rembg[cpu]"
```

## Usage

1. Put your image in the project folder and name it `img.png` (or change `input_path` in `main.py`).
2. Run the script:

```bash
python main.py
```

3. The result is saved as `output.png`.

The model is downloaded on the first run, so it takes longer and needs an internet connection.

## How It Works

1. The input image is read as bytes.
2. `rembg.remove()` separates the foreground from the background.
3. The result is written to a new PNG file.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
