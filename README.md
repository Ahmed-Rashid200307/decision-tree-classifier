# Titanic Decision Tree Classifier

This project demonstrates how to use a Decision Tree Classifier to predict survival on the Titanic dataset using scikit-learn and pandas.

## Files

- [`decision-tree-classifier.ipynb`](decision-tree-classifier.ipynb): Main Jupyter notebook containing all code for data loading, preprocessing, model training, evaluation, and visualization.
- [`titanic.csv`](titanic.csv): Titanic passenger data used for training and testing the classifier.

## Usage

1. **Install dependencies**  
   Make sure you have Python and the following packages installed:
   - pandas
   - scikit-learn
   - matplotlib

   You can install them using pip:
   ```sh
   pip install pandas scikit-learn matplotlib
   ```

2. **Run the notebook**  
   Open [`decision-tree-classifier.ipynb`](decision-tree-classifier.ipynb) in Jupyter Notebook or VS Code and run all cells.

## Workflow

- Load Titanic data from [`titanic.csv`](titanic.csv).
- Select features: `Pclass`, `Sex`, `Age`, `Fare`.
- Encode categorical variables.
- Split data into training and testing sets.
- Train a Decision Tree Classifier.
- Evaluate accuracy.
- Visualize the decision tree.
- Make predictions for sample passengers.

## Example Prediction

To predict survival for a passenger with:
- Pclass: 3
- Sex: male (encoded as 1)
- Age: 25
- Fare: 70

Use:
```python
clf.predict([[3, 1, 25, 70]])
```

## License

This project is for educational purposes.