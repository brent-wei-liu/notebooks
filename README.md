# notebooks

Jupyter notebooks environment managed with conda.

## Setup

```bash
conda env create -f environment.yml
conda activate notebooks
```

## Launch

```bash
conda activate notebooks
jupyter lab
```

## Add packages

Edit `environment.yml`, then:

```bash
conda env update -f environment.yml
```
