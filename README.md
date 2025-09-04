# Sentiment Analysis with Different Sampling Techniques

This project investigates the impact of different sampling techniques on sentiment analysis performance using Amazon product reviews.

## 📊 Project Overview

This study compares 3 different sampling techniques using the Amazon Reviews Dataset:

- **Simple Random Sampling**: Random selection of samples
- **Stratified Sampling**: Sampling while preserving class proportions
- **Balanced Sampling**: Equal number of samples from each class

## 🗂️ Dataset

**Source**: [Amazon Reviews Dataset - Daniel Ihenacho (Kaggle)](https://www.kaggle.com/datasets/danielihenacho/amazon-reviews-dataset)

Dataset characteristics:
- **Total reviews**: 17,341
- **Classes**: Positive (9,503), Neutral (6,303), Negative (1,534)
- **Features**: sentiment, cleaned_review, cleaned_review_length, review_score

## 🏗️ Project Structure

```
SAMPLING2/
│
├── Notebook/
│   └── main.ipynb            # Main analysis notebook
│
├── README.md
├── requirements.txt
└── .gitignore
```

**Note**: The dataset is not included in this repository. Please download the dataset from the Kaggle link above and place it in a `data/` folder.

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/username/sampling-sentiment-analysis.git
cd sampling-sentiment-analysis
```

2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/danielihenacho/amazon-reviews-dataset) and extract it to a `data/` folder in the project root.

3. Install required packages:
```bash
pip install -r requirements.txt
```

4. Start Jupyter Notebook:
```bash
jupyter notebook
```

5. Open and run `Notebook/main.ipynb`.

## 📈 Methodology

### 1. Data Preprocessing
- Handling missing values
- Text preprocessing and TF-IDF vectorization
- Label encoding (negative: 0, neutral: 1, positive: 2)

### 2. Sampling Techniques

#### Simple Random Sampling
- Random selection of 6,000 samples
- Class distribution not preserved

#### Stratified Sampling  
- Train-test split preserving original class proportions
- Test size: 20%

#### Balanced Sampling
- Equal number of samples from each class (1,534 each)
- Total: 4,602 samples

### 3. Model
- **Algorithm**: Logistic Regression
- **Feature Extraction**: TF-IDF (max_features=5000)
- **Evaluation**: Precision, Recall, F1-Score, Accuracy

## 📊 Results

| Sampling Method | Accuracy | Macro F1 | F1-Negative | F1-Neutral | F1-Positive |
|-----------------|----------|----------|-------------|------------|-------------|
| Simple Random   | 0.79     | 0.64     | 0.32        | 0.74       | 0.87        |
| Stratified      | 0.84     | 0.73     | 0.47        | 0.80       | 0.91        |
| Balanced        | 0.77     | 0.77     | 0.78        | 0.69       | 0.83        |

### 🔍 Key Findings

1. **Stratified Sampling** achieved the highest overall accuracy (84%)
2. **Balanced Sampling** showed the best performance for minority class (negative) with F1: 0.78
3. **Simple Random** had the lowest performance, especially for negative class

## 🛠️ Technologies Used

- **Python 3.8+**
- **pandas**: Data manipulation
- **scikit-learn**: Machine learning
- **matplotlib & seaborn**: Data visualization
- **numpy**: Numerical computations

## 📝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## 👤 Author

**Ahmet Emre**

## 🙏 Acknowledgments

- Daniel Ihenacho - For providing the Amazon Reviews Dataset
- Kaggle - For dataset hosting
