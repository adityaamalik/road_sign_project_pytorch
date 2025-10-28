Road Sign Classification Project

## 1. Project Setup

1. \*\*Clone the repository

2. Create and activate a Python Virtual Environment

   ```bash
   git clone ...
   cd road_sign_project
   ```

3. Install the required libraries
   ```bash
   pip install torch torchvision pandas jupyter matplotlib pillow kaggle
   ```

## 2. Data Download

This project uses the "Traffic Signs Preprocessed" dataset from Kaggle. The data is **not** tracked by Git.

You must download it and place it in the `data/` folder.

## 3. Current Progress

- **`1-Data-Exploration.ipynb`**: This notebook loads the dataset from the `.pickle` files, inspects the data structure (using `.shape`), and visualizes a sample image using Matplotlib.
  - **Note:** Use `data1.pickle` for clear visualization.
  - **Note:** Use `data2.pickle` or `data3.pickle` for actual model training, as they are mean-normalized.
