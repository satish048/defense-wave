# Defense Wave — ML-Based Network Intrusion Detection

A Flask web application that uses machine learning to detect anomalous network
behavior and classify authentication failures in real time. Built as my final-year
B.Tech project (Computer Science — AI & ML).

![Home page](docs/screenshots/home.png)

## What it does

Traditional intrusion detection systems struggle with high false-positive rates
and don't adapt well to new attack patterns. This project takes a multi-model
machine learning approach instead: it trains several classifiers on network
traffic data and lets you compare them, then use the best one for predictions.

- **Exploratory Data Analysis** — visualizes the network security dataset
  (packet size, latency, CPU/memory usage, auth failures, etc.) with
  distribution plots and a correlation heatmap.
- **Model training & comparison** — trains K-Nearest Neighbors, Support Vector
  Classifier, and Naive Bayes on the dataset and reports accuracy, precision,
  recall, and F1-score for each, for both anomaly detection and auth-failure
  classification.
- **Predictions** — single-record prediction via a form, or batch prediction
  by uploading a CSV.
- **Class imbalance handling** — uses SMOTE to balance normal vs. anomalous
  samples during training so the models aren't biased toward the majority class.

![EDA feature distributions](docs/screenshots/eda-feature-distributions.png)

![Model performance comparison](docs/screenshots/performance-comparison.png)

## Tech stack

- **Backend:** Flask
- **ML:** scikit-learn (KNN, SVC, Naive Bayes), imbalanced-learn (SMOTE)
- **Data:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Frontend:** HTML/CSS/JS (Jinja templates)

## Project structure

```
defense-wave/
├── app.py                  # Flask app setup
├── main.py                 # entry point
├── routes.py                # routes: EDA, training, prediction
├── ml_utils.py               # model training/evaluation/prediction logic
├── Dataset/
│   └── network_security_dataset.csv
├── models/                  # pre-trained model + scaler files (.pkl)
├── templates/                 # HTML pages (home, eda, performance, prediction)
├── static/                   # CSS/JS
└── docs/screenshots/             # README images
```

## Running it locally

```bash
git clone https://github.com/satish048/defense-wave.git
cd defense-wave
pip install -r requirements.txt
python main.py
```

The app runs at `http://localhost:5000`. From there you can explore the EDA
page, train/compare models, and make predictions using the bundled dataset
and pre-trained models, or retrain on your own data.

## Notes

- Pre-trained models are included under `models/` so predictions work out of
  the box without retraining.
- This was built as an academic project to explore how classical ML
  algorithms perform on network security classification tasks — not a
  production-grade IDS.

## License

MIT
