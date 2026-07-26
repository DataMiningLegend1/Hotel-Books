# Hotel Booking Cancellation Prediction — Decision Trees

A machine learning project that uses decision tree classification to predict hotel booking cancellations. Completed for **CAP 5610 — Machine Learning**.

## Overview

This project builds and evaluates a decision tree model on a hotel bookings dataset to predict whether a given reservation will be honored or cancelled. The goal is to identify the booking features that most strongly influence cancellation and to assess how well a decision tree can classify outcomes.

## Repository Contents

| File | Description |
|------|-------------|
| `Hotel_Booking_D-Tree_ml_notebook.ipynb` | Main Jupyter notebook: data loading, preprocessing, model training, and evaluation |
| `hotel_booking (1).csv` | The hotel bookings dataset used for training and testing |

## Dataset

The dataset contains hotel reservation records with features such as lead time, arrival date, number of guests, room type, deposit type, and booking channel, along with a label indicating whether the booking was cancelled.

## Methods

The notebook covers a standard supervised-learning workflow:

1. **Data exploration** — inspecting distributions, missing values, and class balance
2. **Preprocessing** — handling missing data and encoding categorical features
3. **Model training** — fitting a decision tree classifier
4. **Evaluation** — accuracy, precision/recall, and inspection of the tree structure and feature importance

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas, numpy, scikit-learn, matplotlib

Install the dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

## Usage

Clone the repository and open the notebook:

```bash
git clone https://github.com/DataMiningLegend1/Hotel-Books.git
cd Hotel-Books
jupyter notebook Hotel_Booking_D-Tree_ml_notebook.ipynb
```

Run the cells in order from top to bottom to reproduce the analysis and results.

## Author

**Davie Mdumuka** — CAP 5610, Machine Learning
