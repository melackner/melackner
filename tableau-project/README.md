# Tableau Data Preparation Project

This project contains data cleaning and preparation workflows for Tableau Public visualizations.

## Project Structure

```
tableau-project/
├── data/
│   ├── raw/          # Original data files (not tracked in git)
│   └── processed/    # Cleaned data ready for Tableau
├── notebooks/        # Jupyter notebooks for data preparation
└── README.md
```

## Workflow

1. **Add raw data** - Place your original data files in `data/raw/`
2. **Process data** - Use notebooks in `notebooks/` to clean and transform
3. **Export for Tableau** - Save processed files to `data/processed/`
4. **Connect in Tableau Public** - Import the processed CSV/Excel files

## Data Sources

(Add your data sources here)

## Notes for Tableau Public

- Tableau Public works best with clean, flat CSV or Excel files
- Keep file sizes manageable (under 15 million rows)
- Use descriptive column names
- Ensure dates are in a consistent format (YYYY-MM-DD recommended)
