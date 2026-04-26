# ⚽ Soccer Results Analytics — Spark Streaming & ML

## 📌 Overview

This project implements a complete data pipeline to analyze Mauritanian soccer match results using:

* Apache Spark (data processing)
* Apache Kafka (stream simulation)
* Spark Structured Streaming (real-time processing)
* Parquet (storage)
* Spark MLlib (prediction)

The pipeline combines historical data with scraped data from Flashscore to simulate real-world analytics.

---

## 📂 Project Structure

```
mini-project-spark-football/
├── data/
├── notebooks/
│   ├── prepare_data.ipynb
│   └── train_model.ipynb
├── src/
│   ├── producer.py
│   └── stream_job.py
├── outputs/
├── checkpoints/
└── README.md
```

---

## ⚙️ Requirements

Install dependencies:

```bash
pip install pyspark kafka-python beautifulsoup4 requests
```

---

## 🚀 How to Run

### 1. Start Kafka

```bash
zookeeper-server-start.sh config/zookeeper.properties
kafka-server-start.sh config/server.properties
kafka-topics.sh --create --topic matches --bootstrap-server localhost:9092
```

---

### 2. Prepare Data

Run:

```
notebooks/prepare_data.ipynb
```

✔ cleans historical data
✔ creates features (goals, result, etc.)
✔ saves in Parquet

---

### 3. Run Producer

```
python src/producer.py
```

✔ reads prepared data
✔ sends matches to Kafka
✔ simulates real-time stream

---

### 4. Run Streaming

```
python src/stream_job.py
```

✔ reads from Kafka
✔ computes real-time statistics
✔ saves results in Parquet

---

### 5. Train Model

```
notebooks/train_model.ipynb
```

✔ trains model on historical data
✔ tests on scraped data

---

## 🌐 Scraping Source

Data is collected from:

👉 Flashscore

### Approach:

* HTTP requests using `requests`
* HTML parsing using `BeautifulSoup`
* extraction of:

  * teams
  * scores
  * dates

✔ data cleaned and aligned with historical dataset
✔ used as test dataset for ML


Key Features

* total_goals
* goal_difference
* match_result (target variable)

---

##  Machine Learning

* Task: match result prediction
* Model: Logistic Regression
* Train: historical data
* Test: Flashscore data

---

## Limitations

* limited data
* simple features
* scraping not always stable


## Improvements

* add team performance features
* improve scraping automation
* test advanced ML models

