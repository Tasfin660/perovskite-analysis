# Oxide Materials Data Analysis

A beginner-friendly computational materials science project exploring an
oxide-materials dataset with Python.

## Project objective

Explore an existing materials dataset and investigate how selected
descriptors relate to material properties, with a focus on formation
energy.

## Dataset

- **Dataset name:** `wolverton_oxides`
- **Accessed through:** Matminer's `load_dataset()` function
- **Number of entries in this project:** 4,914

The dataset is treated as an oxide-materials dataset.

## Tools used

- Python
- Jupyter Notebook
- Matminer
- Pandas
- NumPy
- Matplotlib
- Seaborn

## What the notebook does

1.  Loads and inspects the dataset.
2.  Checks data types and missing values.
3.  Converts selected columns to numeric values.
4.  Explores the relationship between lattice parameter `a` and
    formation energy (`e_form`).
5.  Compares formation energy across B-site elements (`atom b`).
6.  Calculates and visualizes correlations among selected variables.
7.  Explores the relationship between lattice parameter `a` and PBE band
    gap (`gap pbe`).

## Main outputs

- Dataset overview and summary statistics
- Scatter plot of lattice parameter `a` vs. formation energy
- Formation-energy comparison across B-site elements
- Correlation matrix heatmap
- Scatter plot of lattice parameter `a` vs. PBE band gap

## References

- [Matminer documentation](https://hackingmaterials.lbl.gov/matminer/)
- [Dataset DOI](https://doi.org/10.18126/h15n-7wu8)
