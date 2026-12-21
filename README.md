# FAME-tests

> **Archived project.** This repository is no longer maintained. The instructions
> below document how the project was run; they will not work unmodified on current
> systems. See *Environments* for details.

## Environments

Two environments have been recorded:

| File | Date | Python | torch | detectron2 commit | Platform |
|---|---|---|---|---|---|
| `requirements.txt` | early 2021 | 3.8 | 1.7.1 | `f6388d0` | Linux / Intel macOS |
| `requirements-2023-macos-arm64.txt` | Sept 2023 | 3.9.6 | 2.0.1 | `8c4a333` | macOS, Apple Silicon |

The original 2021 environment does not install on Apple Silicon (no torch 1.7.1
builds) and requires Python 3.8, which is end-of-life. The 2023 rebuild uses newer
package versions; results may differ slightly from the original runs.

## Getting started

### Install

Clone this repository:

```bash
git clone https://github.com/nvanderperren/FAME-tests.git && cd FAME-tests
```

Create a virtual environment with the Python version listed above, then install
in this order:

```bash
export SKLEARN_ALLOW_DEPRECATED_SKLEARN_PACKAGE_INSTALL=True   # pyfacy depends on the deprecated 'sklearn' package
grep -v detectron2 requirements.txt > /tmp/req.txt
pip install -r /tmp/req.txt
pip install --no-build-isolation "$(grep detectron2 requirements.txt)"
```

Known issues with the 2021 environment: PyYAML 5.1 does not build with recent
setuptools/Cython.

### Prepare dataset (Kunstenpunt only)

The workflow needs a CSV with colums _image path_ (= absolute path of image) and _name_ (name of person on picture or unknown).
The script `preparations_KP.py` creates this CSV for the Kunstenpunt images.

1. mount the hard disk
2. add portret and production folders in the `production_dirs` and `portret_dirs` variables in `preparations_KP.py`
3. start the script: `python3 preparations_KP.py`

### Start the workflow

The workflow needs a CSV with columns _image path_ (= absolute path of image) and _name_ (name of person on picture or unknown).

You can adjust some parameters in `workflow.py`:

1. treshold: is now 0.7
2. csv_file: is now `data/filenames.csv`, which is created in the first step

Then, start the script:

```bash
python3 workflow.py
```

### (Optional) Prepare data for labeling tool

(dit stuk moet nog beter uitgewerkt worden)

[EURECA project](https://tw06v072.ugent.be/eureca) is used to validate the results. To set up the labeling tool, some files need to be created. The `scripts/prepare_labeling.py` script creates these files.

Start the script with `python3 scripts/prepare_labeling.py`.

You'll see that a `data/labeling` folder is created in which you can find two CSV files.

## Results

You will find:

1. a csv with predictions (`predictions.csv`) in the `data/` folder
2. cropped faces in the `data/faces/` folder
3. a visualisation of the clusters in the `data/clusters/` folder
4. a UMAP visualisation (`UMAP_clusters.html`) in the `data/` folder
5. files needed for the labeling tool in the `data/labeling/` folder:
   1. `images.csv`: a list with face ID, path of cropped image, predictions and alike faces of each found face 
   2. `metadata.csv`: additional metadata per face (cropped image)
