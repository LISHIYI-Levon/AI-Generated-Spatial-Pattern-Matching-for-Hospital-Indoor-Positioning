This repository provides the implementation for visualizing and comparing indoor localization trajectories, including the ground truth path, KNN-based localization path, and AI-PDR localization path.

## Project Structure

```
├── Data/
│   ├── Radio Map
│   ├── Ground Truth Path
│   ├── KNN Path
│   └── AI-PDR Path
├── SC2.ipynb
├── Map_AP_green.png
└── README.md
```

## Contents

- **Data/**  
  Contains the Radio Map, Ground Truth trajectory, KNN localization results, and AI-PDR localization results.

- **SC2.ipynb**  
  Jupyter Notebook for data loading, trajectory processing, and visualization.

- **Map_AP_green.png**  
  Floor map used for trajectory visualization.

## Requirements

- Python 3.9 or later
- Jupyter Notebook

Required Python packages:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
```

## How to Run

1. Download or clone this repository.

2. Open `SC2.ipynb` using Jupyter Notebook.

3. Modify the file paths in the notebook according to the location of the downloaded project on your computer.

4. Run all cells in order.

The notebook will automatically load the data from the **Data** folder and generate trajectory visualization results.

## Output

The notebook visualizes and compares:

- Ground Truth trajectory
- KNN localization trajectory
- AI-PDR localization trajectory

## Notes

- Keep the original folder structure unchanged.
- If the notebook cannot find the data files, update the file paths to match your local directory.
- It is recommended to use relative paths instead of absolute paths for better portability.
