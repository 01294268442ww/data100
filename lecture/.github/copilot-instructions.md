# Copilot Instructions for Data 100 Lecture Workspace

## Big Picture
This workspace contains Jupyter notebooks for UC Berkeley's Data 100 course lectures on Principles and Techniques of Data Science. Each `lecXX.ipynb` notebook demonstrates data manipulation, analysis, and visualization techniques using real datasets stored in the `data/` folder.

Major components:
- Lecture notebooks (lec02.ipynb to lec05.ipynb): Educational code examples
- Data folder: CSV/TSV datasets (e.g., CDC tuberculosis, population estimates, elections)

Data flows: Notebooks read from `data/`, process with pandas, visualize with matplotlib/seaborn.

## Developer Workflows
- No build system; run notebooks cell-by-cell in VS Code or Jupyter.
- Kernel: Python with pandas, numpy, matplotlib, seaborn.
- Debugging: Use cell outputs; print df.head() for inspection.

## Project Conventions
- Imports: `import pandas as pd`, `import numpy as np`, `import matplotlib.pyplot as plt`, `import seaborn as sns`
- Pandas settings: `pd.set_option('display.max_rows', 30)`, `pd.set_option('display.float_format', '{:.2f}'.format)`
- Plot settings: `plt.rcParams['figure.figsize'] = (12, 9)`, `sns.set_context('talk')`
- Data paths: Relative paths like `'data/filename.csv'`
- Common patterns: `df = pd.read_csv(path)`, `df.merge(other, on='key')`, `df.groupby('col').agg({'col2': 'mean'})`, `sns.barplot(data=df, x='x', y='y')`

## Examples
- Reading data: `tb_df = pd.read_csv('data/cdc_tuberculosis.csv')`
- Merging: `merged = tb_df.merge(pop_df, left_on='state', right_on='NAME')`
- Plotting: `plt.figure(); sns.lineplot(data=df, x='year', y='incidence'); plt.show()`

Reference: lec05.ipynb for advanced joins and aggregations.