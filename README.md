## Real-Time Weather Streaming Pipeline (Kafka + Spark + Grafana)

A simple real-time data engineering project that streams live weather data from the OpenWeather API into **Kafka**, processes it with **Spark Structured Streaming**, and prepares it for monitoring/visualization (e.g., Grafana).

---

## 🚀 Architecture

```
OpenWeather API → Kafka Producer → Kafka Topic → Spark Streaming Consumer → Console / Dashboard
```

---

## 📂 Project Structure

```
stream-weather-kafka-spark-grafana/
│
├── configs/
├── requirements.txt
├── weather_kafka_producer.py
├── spark_kafka_consumer.py
└── README.md
```

---

## 🧩 Components

### 1️⃣ Kafka Producer (`weather_kafka_producer.py`)

* Fetches live weather data from OpenWeather API
* Generates random latitude/longitude coordinates
* Sends JSON messages to Kafka topic: `weather_topic`
* Streams data continuously (1-second interval)

### 2️⃣ Spark Consumer (`spark_kafka_consumer.py`)

* Uses Spark Structured Streaming
* Connects to Kafka (`localhost:9093`)
* Parses incoming JSON using defined schema
* Outputs structured weather data to console (can be extended to DB/Grafana)

---

## 🛠 Tech Stack

* Python
* Apache Kafka
* Apache Spark (Structured Streaming)
* OpenWeather API
* Grafana (for visualization layer)

---

## ⚙️ Installation

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

Example `requirements.txt`:

```txt
pyspark
kafka-python
requests
```

---

## ▶️ How to Run

### Start Kafka (locally)

Ensure Kafka is running on:

```
localhost:9093
```

### Run Producer

```bash
python weather_kafka_producer.py
```

### Run Spark Consumer

```bash
python spark_kafka_consumer.py
```

You should see structured weather data streaming in your console.

---

## 🔍 What This Project Demonstrates

* Real-time data ingestion with Kafka
* Streaming data processing with Spark
* JSON schema parsing in Spark
* End-to-end streaming pipeline architecture
* Foundation for monitoring dashboards (Grafana)

---

## 💡 Possible Improvements

* Store streaming data in PostgreSQL / InfluxDB
* Integrate Grafana dashboards
* Deploy via Docker Compose
* Add fault tolerance & logging
* Secure API keys using environment variables
