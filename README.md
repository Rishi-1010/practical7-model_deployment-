# practical7-model_deployment

## 🎵 Music Recommendation System with Ensemble Learning

A machine learning project that implements an **Ensemble Learning** approach combining **Random Forest** and **XGBoost** algorithms to predict song popularity and provide personalized music recommendations.

## 📋 Project Overview

This project demonstrates:
- **Ensemble Learning**: Combining multiple ML models for improved predictions
- **Random Forest**: Tree-based ensemble algorithm for regression
- **XGBoost**: Gradient boosting framework for high-performance predictions
- **Model Evaluation**: Comprehensive metrics including RMSE, Accuracy, Precision, and Recall
- **Interactive UI**: Jupyter widget-based recommendation system with real-time filtering

## 🚀 Features

### 1. Ensemble Model Training
- Trains Random Forest and XGBoost models independently
- Creates ensemble predictions using:
  - **Simple Average**: Equal weight (50-50)
  - **Weighted Average**: Custom weights (40% RF, 60% XGBoost)

### 2. Model Evaluation
- Compares individual and ensemble models
- Evaluation metrics:
  - **RMSE** (Root Mean Squared Error)
  - **Accuracy** (classification into Low/Medium/High popularity)
  - **Precision** and **Recall** scores
- Identifies the best performing model

### 3. Interactive Recommendation System
- **Genre Selection**: Filter by music genre or view all
- **Slider Controls**:
  - Minimum Energy level
  - Minimum Danceability
  - Minimum Popularity threshold
- **Model Selection**: Choose between Ensemble, Random Forest, or XGBoost
- **Top N Recommendations**: Display 3-15 personalized song recommendations
- **Styled Output**: Beautiful HTML-formatted results with artist info and metrics

## 📊 Dataset

The project uses `data_w_genres_preprocessed_full.csv` which contains:
- Song features (energy, danceability, popularity, etc.)
- Genre information (one-hot encoded)
- Artist metadata
- Normalized/preprocessed numerical features

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Setup

1. Clone the repository:
```bash
git clone https://github.com/Rishi-1010/practical7-model_deployment-.git
cd practical7-model_deployment-
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Ensure the dataset is in the same directory:
```
practical7/
├── Ensemble_Learning.ipynb
├── data_w_genres_preprocessed_full.csv
├── README.md
└── requirements.txt
```

## 📖 Usage

### Running the Notebook

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `Ensemble_Learning.ipynb`

3. Run all cells sequentially:
   - **Cell 1**: Load data and prepare train/test split
   - **Cell 2**: Train Random Forest and XGBoost models
   - **Cell 3**: Generate predictions
   - **Cell 4-6**: Evaluate and compare models
   - **Cell 7-12**: Interactive recommendation system UI

### Using the Recommendation System

1. **Select Your Preferences**:
   - Choose a genre from the dropdown
   - Adjust energy, danceability, and popularity sliders
   - Select number of recommendations (3-15)
   - Choose prediction model

2. **Get Recommendations**:
   - Click "🎵 Get Recommendations" button
   - View personalized song suggestions
   - Explore predictions with confidence scores

3. **Experiment**:
   - Try different genre combinations
   - Adjust sliders to explore various music styles
   - Compare results across different models

## 📈 Results

The ensemble model combines the strengths of both algorithms:
- **Random Forest**: Robust against overfitting, handles non-linear relationships
- **XGBoost**: High accuracy, efficient gradient boosting
- **Ensemble**: Improved generalization and reduced prediction variance

Expected performance metrics (example):
- RMSE: ~10-15 (on normalized popularity scale)
- Accuracy: 60-70% (for Low/Medium/High classification)
- Precision & Recall: 55-65%

## 🔧 Technical Details

### Models
- **Random Forest**: 100 estimators, default hyperparameters
- **XGBoost**: 100 estimators, learning_rate=0.1, max_depth=5
- **Ensemble Weights**: 0.4 (RF) + 0.6 (XGBoost)

### Evaluation Strategy
- 80-20 train-test split
- Popularity binning for classification metrics: [0-33: Low, 33-66: Medium, 66-100: High]
- Weighted averaging for multi-class precision/recall

### Interactive UI
- Built with `ipywidgets`
- Real-time filtering and prediction
- Responsive HTML/CSS styled output
- Error handling for edge cases

## 📁 Project Structure

```
practical7-model_deployment-/
│
├── Ensemble_Learning.ipynb          # Main notebook with all code
├── data_w_genres_preprocessed_full.csv  # Dataset
├── README.md                        # This file
└── requirements.txt                 # Python dependencies
```

## 🤝 Contributing

This is an academic project for Practical 7. Feel free to:
- Report issues
- Suggest improvements
- Fork and experiment with different ensemble techniques

## 📝 License

This project is created for educational purposes.

## 👨‍💻 Author

**Rishi**
- GitHub: [@Rishi-1010](https://github.com/Rishi-1010)

## 🙏 Acknowledgments

- Dataset: Music features dataset with genre information
- Libraries: scikit-learn, XGBoost, pandas, ipywidgets
- Ensemble learning concepts from ML coursework

---

**Note**: Make sure to have the CSV file in the same directory as the notebook before running!

🎵 Enjoy discovering new music with machine learning! 🎶
