[Lee esta página en español](README.md)

# ArcanaCart

It analyzes your copies of Game Boy Advance games on your computer and writes a report of what it finds.

![ArcanaCart identifies your copy, searches for data inside it and writes a report.](docs/images/overview.en.svg)

## The idea in one minute

You have your copy of a game and a version changed by fans. You want to know what changed, without altering your original files and without uploading them to the internet.

With ArcanaCart you do it on your computer:

1. **🔎 Identify.** It computes the fingerprint of your copy to know which one it is.
2. **🧩 Apply.** It creates a new copy with the patch of the change.
3. **⚖️ Compare.** It shows the differences between two files.
4. **📄 Review.** You open a report with what was read, what was inferred and what is missing.

It does not recover the original code of the game or a whole campaign. It brings no games: you provide your own copies.

## Words you will find

| Word | What it means |
| --- | --- |
| ROM | The file with the copy of a console game. |
| Fingerprint | A code computed from a file. If one byte changes, the code changes. |
| UPS patch | A file that keeps the changes of a modification. |
| Synthetic example | A test file made up for the project. It is not a game. |

## Quick start

You need [Git](https://git-scm.com/downloads) and [Python](https://www.python.org/downloads/) 3.10 or later, the program that runs the project. Type this in PowerShell, the command window of Windows:

```powershell
git clone https://github.com/SVN11X/arcanacart
cd arcanacart
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
arcanacart doctor
python examples/generate_synthetic.py --out workspace/demo
arcanacart pipeline --rom workspace/demo/synthetic.gba --profile fe8-us --tables workspace/demo/tables.json --out workspace/demo/analysis
```

At the end you see `"status": "completed"`. Open `workspace/demo/analysis/report.html` in the browser. The example uses a made up file, so you also see a warning about an unknown variant. On Linux, activate the environment with `source .venv/bin/activate`. The program answers in Spanish.

## One step further: what happens inside

![The result keeps apart what was read from the file, what was inferred and what is still unknown.](docs/images/evidence.en.svg)

The program validates the file, searches for compressed blocks and reads tables whose location is documented for that exact copy. The result keeps apart what was read from the file, what was inferred and what is still unknown. It uses no external services and sends no data.

## Go deeper

Most documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See every guide, function and test | [Reference](docs/reference.md) |
| Install it step by step | [Installation](INSTALLATION.md) |
| Know each command | [Commands](CLI_REFERENCE.md) |
| Work with FE7 and FE8 on Windows | [FE7 and FE8 guide](EJECUTAR_FE7_FE8.md) |
| Understand the code | [Architecture](ARCHITECTURE.md) |

## Contributing

Read the [contributing guide](CONTRIBUTING.md) before you propose a change. Do not upload games or content extracted from them.

## License

The code uses the [MIT](LICENSE) license, which allows using and changing it. The license does not cover the content you analyze.
