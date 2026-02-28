- Can turn the what if section into a true place to input only the available data by filling the missing input data as follows:
  - numeric: mean or median
  - categorical: most frequent

## Feature Engineering & Data Utilization
- Add more feature engineering.
- Analyze why the model makes certain predictions.

## Model Development
- Design and train neural network–based models.
- Experiment with transformer architectures and compare their performance with baseline models (e.g., decision trees).

## Hugging Face Space Improvements
Enhance the interface with visualizations:

### Predicted vs Actual Scatter Plot
- **Purpose:** Check calibration — are high probabilities really defaults?  
- **Chart:** Scatter plot with actual target vs predicted probability.  
- Optional: Add jitter to `y_true` for better visibility (since it’s 0/1).

### ROC Curve
- **Purpose:** Compare model predictions to true labels and visualize classification threshold trade-offs.

### Precision-Recall Curve
- **Purpose:** Especially useful if defaults are rare (class imbalance).  
- **Chart:** Precision vs recall for different thresholds.

### Predicted vs Input Feature Plot
- **Purpose:** Check how predictions change with a key feature.  
- **Chart:** Scatter or box plot of feature vs predicted probability.  
- Optional: Group by categorical variable.