# KNN (K-Nearest Neighbors)

A Python implementation of the K-Nearest Neighbors (KNN) machine learning algorithm.

## Overview

This repository contains a clean and efficient implementation of the KNN algorithm, one of the simplest yet most effective supervised learning algorithms for classification and regression tasks.

## Features

- Simple and intuitive implementation
- Support for classification tasks
- Configurable distance metrics (Euclidean, Manhattan, etc.)
- Easy-to-use API

## Installation

```bash
git clone https://github.com/RITHESH218/KNN.git
cd KNN
```

## Usage

```python
from knn import KNN

# Initialize the model
model = KNN(k=3)

# Train the model
model.fit(X_train, y_train)

# Make predictions
predictions = model.predict(X_test)
```

## Requirements

- Python 3.7+
- NumPy
- Pandas (optional)
- Scikit-learn (optional, for evaluation metrics)

## Algorithm Details

KNN works by:
1. Storing all training data points
2. For each prediction, finding the K nearest neighbors to the query point
3. Taking the majority class (or average value) as the prediction

## Complexity

- **Time Complexity**: O(n*d) per query (n = training samples, d = dimensions)
- **Space Complexity**: O(n*d)

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## Author

RITHESH218

## License

MIT License
