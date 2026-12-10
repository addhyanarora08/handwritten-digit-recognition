# Handwritten Digit Recognition

I built this project to practice supervised learning after completing
Andrew Ng's regression and classification course.

The notebook trains a logistic regression model to classify digits 0–9
from 8 × 8 grayscale images in scikit-learn's `load_digits` dataset.

## Results

- Test accuracy: 95.6%
- One mistake I inspected: The model predicted "6" for an image of
  "1". I noticed that the 1 had a thick, slightly slanted stroke and a faint base..

## How to run

Open `handwritten_digits.ipynb` in Google Colab and choose Runtime → Run all.
