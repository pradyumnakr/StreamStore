# StreamStore 🛍️

A real-time order processing system powered by Apache Kafka and Python.

![Architecture](Kafka.png)

## Overview
StreamStore demonstrates a producer-consumer architecture where:
- **Producer**: Generates and sends order events to a Kafka topic.
- **Consumer**: Listens to the topic and processes orders in real-time.

## Prerequisites
- Docker & Docker Compose
- Python 3.9+

## Setup

1. **Start Kafka Cluster**
   ```bash
   docker-compose up -d
   ```

2. **Install Dependencies**
   It is recommended to use a virtual environment.
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

## Usage

### 1. Start Support Services
Ensure Kafka is running:
```bash
docker-compose ps
```

### 2. Run the Consumer (Tracker)
Start the order tracker to listen for incoming orders:
```bash
python3 tracker.py
```

### 3. Run the Producer
In a separate terminal, simulate orders:
```bash
python3 producer.py
```

## Technologies
- **Confluent Kafka**: Python client for Apache Kafka.
- **Docker**: Containerization for Kafka and Zookeeper.
