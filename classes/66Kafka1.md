# CDE Bootcamp 3.0 Finale: Apache Kafka & Real-Time Event Streaming Masterclass

> *"Batch pipelines tell you what happened yesterday. When hackers are draining a bank account in milliseconds or Black Friday orders are surging across global storefronts, waiting for a nightly cron job is already too late. Apache Kafka transforms your data platform from a fragile spaghetti mess into a decoupled, fault-tolerant, real-time nervous system."*
>
> — **Ayodeji Ajayi**

**Date:** November 27, 2026 (Bootcamp Grand Finale Session)  
**Duration:** 109 Minutes  
**Lead Instructor:** Ayodeji Ajayi (Data Engineer & CDE Community Lead)  
**Curriculum Module:** 12 Real-Time Data Streaming (Final Learning Module of CDE Bootcamp 3.0) — Life Before Kafka, Event Streaming Fundamentals, Cluster Architecture (Controller & Brokers), Topics, Partitions, Replication Factors & Offsets, Producers, Consumers & Consumer Groups, Consumer Lag & Rebalancing, Schema Registry, Serialization/Deserialization, and the Kafka Ecosystem (`Kafka Connect`, `Kafka Streams`, `ksqlDB`)

---

## Executive Overview & Class Atmosphere

Marking the official **final learning session of CDE Bootcamp 3.0**, instructor **Ayodeji Ajayi** opened by congratulating the cohort for their grit, consistency, and resilience across months of intense engineering modules—from Linux, Git, SQL, Python, Docker, Airbyte, and Airflow to AWS Cloud, Terraform, and Apache Spark.

Designed as an accessible, high-impact webinar, this session introduced **Apache Kafka**—the industry-standard distributed event streaming platform originally built at **LinkedIn** and powering companies like **Uber, Netflix, PayPal, and Salesforce**. Despite a brief Nigerian power/network interruption mid-session (handled with classic bootcamp humor!), Ayodeji delivered a crystal-clear architectural breakdown—using relatable everyday analogies like **Chowdeck food delivery**, **book bookmarks**, **secondary school student numbers**, and **card shuffling**—to demystify how real-time event streaming works under the hood.

---

## Part 1: Life Before Kafka — The 3 Legacy Bottlenecks

Before Apache Kafka revolutionized real-time data architecture, engineering teams struggled with three major integration patterns:

```
+-----------------------------------------------------------------------------------------+
|                   THE 3 LEGACY ARCHITECTURAL BOTTLENECKS BEFORE KAFKA                   |
|                                                                                         |
|  1. POINT-TO-POINT "SPAGHETTI" ARCHITECTURE                                             |
|     [ App A ] <---> [ DB 1 ] <---> [ Analytics ] <---> [ Mobile App ] <---> [ Billing ] |
|     * Tightly coupled! Upgrading one database breaks 5 downstream integrations.          |
|                                                                                         |
|  2. TRADITIONAL MESSAGE QUEUES (e.g., RabbitMQ)                                         |
|     [ Producer ] ---> [ Queue ] ---> [ Consumer ] (Message DELETED upon delivery!)      |
|     * Ephemeral / Transient: Like a Chowdeck delivery—once dropped off, it's gone!      |
|       Other downstream apps cannot replay or read historical messages independently.    |
|                                                                                         |
|  3. NIGHTLY BATCH PROCESSING (e.g., Airflow Cron Jobs)                                  |
|     [ Database ] ──(Waits until 2:00 AM!)──► [ Data Warehouse ] ──► [ BI Dashboard ]    |
|     * High Latency: Data is already stale. Impossible to catch real-time fraud!         |
+-----------------------------------------------------------------------------------------+
```

1. **Point-to-Point Complexity (The "Spaghetti Mess"):**
   * Every source system (databases, websites, mobile apps) connected directly to every downstream consumer.
   * **Fragility:** Tightly coupled integrations meant a single schema change or software upgrade cascaded into widespread system outages.
2. **Traditional Message Queues (Ephemeral Delivery):**
   * Tools like **RabbitMQ** solved point-to-point routing, but messages were **transient**: once a consumer read a message, the queue deleted it immediately.
   * Multiple independent teams (e.g., Data Engineering, Fraud Detection, Billing) could not read the same historical stream at their own pace.
3. **High-Latency Batch Processing:**
   * Nightly ETL jobs introduced hours of **latency** (the delay between when an event occurs and when it is processed). If a thief stole a credit card and bought ₦200,000 of airtime, a nightly batch job wouldn't detect the fraud until the next morning—long after the damage was done.

---

## Part 2: How Apache Kafka Changed the Game

Apache Kafka is an **open-source, distributed event streaming platform** built around an **immutable, append-only commit log**.

```
[ Producers ]                         [ APACHE KAFKA CLUSTER ]                      [ Consumers ]
- Web Apps         ──(Push Events)──► +----------------------------------+ ──(Pull)──► - Fraud ML Engine (Real-Time)
- Mobile Apps      ──(Push Events)──► | Decoupled Append-Only Commit Log | ──(Pull)──► - Live BI Dashboard (Seconds)
- Postgres CDC     ──(Push Events)──► | (Retains data on disk for days/  | ──(Pull)──► - S3 Data Lake Sink (Batched)
- IoT Cameras      ──(Push Events)──► |  weeks/permanently!)             | ──(Pull)──► - Billing Microservice
                                      +----------------------------------+
```

### Kafka's 3 Architectural Superpowers:
1. **Complete Decoupling:** Producers write events to Kafka without knowing or caring who reads them; Consumers read from Kafka without affecting Producers.
2. **Persistent Append-Only Log (Replayability):** Unlike traditional queues that delete messages upon consumption, Kafka persists events sequentially on disk based on a configurable **Retention Period** (e.g., 7 days, 30 days, or forever). Any consumer can rewind and replay historical events at any time!
3. **Real-Time Continuous Streaming:** Processes events millisecond-by-millisecond as they happen—powering real-time Uber driver GPS tracking, Netflix live recommendations, and instant credit card fraud blocking.

### Deployment Options in the Cloud:
* **Self-Managed:** Bare-metal servers, Cloud VMs (EC2), or Kubernetes (via **Strimzi** operator) / Docker containers (heavy operational overhead).
* **Confluent Cloud / Platform:** Cloud-agnostic managed Kafka service founded by Kafka's original LinkedIn creators.
* **Cloud-Native Managed Offerings:**
  * **AWS:** Amazon MSK (Managed Streaming for Apache Kafka).
  * **Google Cloud:** Google Cloud Managed Service for Apache Kafka *(Note: distinct from Google Cloud Pub/Sub, which uses similar pub/sub concepts)*.
  * **Microsoft Azure:** Azure Event Hubs (supports Kafka protocol).

> 🔗 **Official Apache Kafka Docs:** [Apache Kafka Documentation & Quickstart](https://kafka.apache.org/documentation/)  
> 🔗 **Confluent Platform Docs:** [Confluent Apache Kafka Introduction](https://docs.confluent.io/platform/current/kafka/introduction.html)

---

## Part 3: Kafka Cluster Architecture — Controller & Brokers

Like Spark and Redshift, Kafka operates as a **distributed master–follower cluster**:

```
+-----------------------------------------------------------------------------------------+
|                               APACHE KAFKA CLUSTER                                      |
|                                                                                         |
|  [ CONTROLLER NODE (The Cluster Coordinator) ]                                          |
|  - Tracks live Broker heartbeats ("Is Broker 1, 2, 3 alive?")                           |
|  - Stores cluster metadata & handles automated leader failover                          |
|  - NEVER stores or routes actual user event payloads!                                   |
|                                           │                                             |
|            ┌──────────────────────────────┼──────────────────────────────┐              |
|            ▼                              ▼                              ▼              |
|  [ BROKER 1 (Storage Server) ]  [ BROKER 2 (Storage Server) ]  [ BROKER 3 (Storage Server) ]
|  - Heavy Disk/SSD Storage       - Heavy Disk/SSD Storage       - Heavy Disk/SSD Storage |
|  - Receives Producer writes     - Stores replicated partitions - Serves Consumer reads  |
+-----------------------------------------------------------------------------------------+
```

1. **Brokers (The Worker Servers):**
   * Individual servers inside the Kafka cluster that store event data on disk and handle read/write network requests from Producers and Consumers.
   * **Hardware Profile:** Unlike Apache Spark (which is **RAM-heavy**), **Kafka Brokers are heavily Disk/Storage-bound** because they persist massive streams of events sequentially on disk.
2. **Controller (The Cluster Leader):**
   * Coordinates cluster state, monitors **heartbeats** from every Broker, maintains metadata, and orchestrates automatic partition failover if a Broker crashes. The Controller never carries message payloads itself.

---

## Part 4: Core Kafka Primitives — Events, Topics, Partitions & Offsets

### 1. Events & Event Streaming
* **Event:** An immutable record of something that happened at a specific timestamp (e.g., `OrderPlaced`, `PaymentSucceeded`, `UserClickedAd`), consisting of a **Key**, **Value**, **Timestamp**, and optional headers.
* **Event Streaming:** Continuously capturing and processing events one by one in real time as they occur.

### 2. Topics (Logical Categories)
* A **Topic** is a named stream used to logically group similar events—analogous to a **Table in a database** or a **Folder on your computer** (e.g., `orders`, `payments`, `website_clicks`).
* Producers write to a topic by name; Consumers subscribe to a topic by name.

### 3. Partitions & Replication Factors (Scaling & Fault Tolerance)
A single topic (like `orders` on Black Friday) can receive millions of events per second—far too much for one Broker disk to handle.

```
Topic: `orders` (Configured with 2 Partitions & Replication Factor = 3)

  [ BROKER 1 ]                    [ BROKER 2 ]                    [ BROKER 3 ]
  +-------------------------+     +-------------------------+     +-------------------------+
  | orders-partition-0 (L)  |     | orders-partition-0 (F)  |     | orders-partition-0 (F)  |
  | orders-partition-1 (F)  |     | orders-partition-1 (L)  |     | orders-partition-1 (F)  |
  +-------------------------+     +-------------------------+     +-------------------------+
  (L = Partition Leader handling reads/writes | F = Follower Replica ensuring zero data loss)
```

* **Partitions:** Topics are split into numbered shards starting from `0` (`Partition 0`, `Partition 1`, `Partition 2`, ...). Splitting a topic into partitions enables **horizontal scalability and parallel consumption**. *(Note: You can increase partition counts later, but you cannot reduce them once created).*
* **Replication Factor:** Defines how many redundant copies of each partition exist across distinct Brokers (standard production value is **`3`**). If **Broker 1** dies completely, **Broker 2** and **Broker 3** still hold full copies of `orders-partition-0` and `orders-partition-1` with zero data loss!

### 4. Offsets (Sequential Message Bookmarks)
Inside each partition, Kafka assigns every incoming event a strictly sequential, immutable integer ID starting at `0` called an **Offset**:

```
Partition 0:  [ Offset 0 ] ──► [ Offset 1 ] ──► [ Offset 2 ] ──► [ Offset 3 ] ──► [ Offset 4 ]
              (12:00:01)       (12:00:02)       (12:00:05)       (12:00:09)       (12:00:12)
                                                                      ▲
                                                      Consumer Committed Offset = 3
                                                      (Acts like a bookmark in a book!)
```

* **Ordering Guarantee:** Kafka guarantees strict chronological ordering **within a single partition** (via increasing Offsets), not globally across different partitions.

---

## Part 5: Producers, Consumers, Consumer Groups, Lag & Rebalancing

### 1. Producers (Event Publishers)
* Any external application (microservices, web backends, IoT sensors, Debezium CDC connectors) that pushes events into a Kafka Topic.
* **Key-Based Partition Routing:**
  * If a Producer sends an event **without a Key** (`key = null`), Kafka distributes events evenly across partitions in a **round-robin** fashion.
  * If a Producer includes a **Key** (e.g., `customer_id = "CUST_42"`), Kafka hashes the key so **all events for `CUST_42` always land in the exact same partition**, preserving strict chronological order for that customer!

### 2. Consumers & Pull Architecture
* Any application (Data Engineering ingestion scripts, real-time analytics engines, warehouse loaders) that subscribes to a Topic and reads events.
* **Pull Model (Never Push):** Consumers *pull* data from Kafka at their own pace rather than Kafka pushing data at them—preventing slow downstream databases from being overwhelmed.
* **Offset Commits:** Consumers periodically commit their latest read Offset back to Kafka. If a Consumer crashes at Offset `4` and restarts an hour later, it checks its bookmark and resumes cleanly at Offset `5`.

### 3. Consumer Groups (Parallel Scaling)
To keep up with high-volume topics, multiple instances of the same consumer application share a `group.id` to form a **Consumer Group**:

```
Topic: `billing` (4 Partitions: P0, P1, P2, P3)

  [ Consumer Group: "billing-service" (2 Instances) ]    [ Consumer Group: "analytics-lake" (1 Instance) ]
  - Instance 1 reads: P0, P1                             - Instance 1 reads: P0, P1, P2, P3 (Overworked!)
  - Instance 2 reads: P2, P3
```

* **The Partition Ownership Rule:** Within a single Consumer Group, **each partition can be read by at most ONE consumer instance** to prevent duplicate processing.
* **Optimal Parallelism:** Match the number of Consumer instances to the number of Topic partitions (e.g., `4` partitions $\leftrightarrow$ `4` consumer instances). If you launch `5` consumers for `4` partitions, the 5th consumer sits completely idle!

### 4. Consumer Lag & Rebalancing
* **Consumer Lag:** The difference between the latest Offset produced into a partition and the latest Offset committed by a Consumer (e.g., Producer is at Offset `13`, Consumer is still at Offset `2` $\rightarrow$ **Lag = 11**). High lag indicates slow consumer processing logic or under-scaled consumer groups.
* **Rebalancing:** Whenever a Consumer instance crashes, shuts down, or joins a Consumer Group (or new partitions are added), Kafka briefly pauses consumption across the group and **reassigns partitions** among the surviving healthy Consumer instances.

---

## Part 6: Schema Registry & Serialization / Deserialization

Kafka Brokers treat all event payloads as raw, opaque **binary bytes (`0`s and `1`s)**—Kafka does not inspect whether a field is an integer, string, or corrupted JSON.

```
[ Producer App ]                                                              [ Consumer App ]
1. Checks Schema Registry ──► [ Confluent Schema Registry ] ◄── 4. Fetches Schema ID #7
   (Validates fields/types)   (Enforces data contracts!)
        │                                                                            ▲
        ▼                                                                            │
2. Serializes object to Bytes (Avro / Protobuf / JSON)                    5. Deserializes Bytes to Object
        │                                                                            │
        └──────────────────► [ Kafka Broker Topic (Raw Bytes) ] ─────────────────────┘
```

1. **Serialization & Deserialization (`SerDe`):**
   * **Serialization (Producer):** Converts structured in-memory objects (Python dicts/Java objects) into compact binary bytes before transmitting over the network.
   * **Deserialization (Consumer):** Converts raw bytes back into structured objects upon reading. Both sides **must** use matching formats (e.g., **Apache Avro**, **Protobuf**, or **JSON**).
2. **Schema Registry:**
   * A companion governance service that acts as a **data quality gatekeeper**.
   * Before publishing, the Producer validates its event schema against the Schema Registry (receiving a Schema ID, e.g., `ID: 7`). If a backend engineer accidentally changes `amount` from a decimal to a text string, the Schema Registry **rejects the malformed event immediately** before it can pollute downstream data lakes!

---

## Part 7: The Wider Apache Kafka Ecosystem

Around the core Kafka Broker cluster sits a rich ecosystem of companion tools:

| Ecosystem Component | Purpose & Role | Real-World Examples |
| :--- | :--- | :--- |
| **Kafka Connect** | Zero-code / configuration-driven integration framework for moving data into and out of Kafka. | **Source Connectors:** Debezium (Postgres/MySQL CDC logs $\rightarrow$ Kafka).<br>**Sink Connectors:** Kafka $\rightarrow$ Snowflake, BigQuery, Amazon S3, Elasticsearch. |
| **Kafka Streams / Apache Flink** | Real-time stream processing engines for transforming, filtering, joining, and windowing streams on the fly. | Real-time fraud detection rules, live sliding-window aggregations. |
| **ksqlDB** | Streaming SQL engine allowing engineers to query and transform live Kafka topics using familiar SQL syntax. | `SELECT user_id, COUNT(*) FROM clicks WINDOW TUMBLING (SIZE 1 MINUTE) GROUP BY user_id;` |
| **Client Libraries** | Language-specific SDKs used by custom producer/consumer applications. | `confluent-kafka` / `kafka-python` (Python), Java, Go, Node.js. |

> 🔗 **Official Kafka Connect Docs:** [Apache Kafka Connect User Guide](https://kafka.apache.org/documentation/#connect)

---

## Part 8: Comprehensive Student Q&A Index

| Student | Core Question | Ayodeji's Technical Clarification |
| :--- | :--- | :--- |
| **Oluwatobi / Student** | *Does Kafka use hardware resources like RAM and Disk, and can its storage ever get full?* | **Yes!** Kafka Brokers rely heavily on **Disk storage** to retain append-only commit logs. To prevent disks from filling up, engineers configure **Retention Policies** based on time (`log.retention.hours = 168` for 7 days) or disk size (`log.retention.bytes`), automatically purging expired log segments. |
| **Josephine Adah** | *When querying or consuming data, do Consumers subscribe to individual Partitions or to the Topic?* | Consumers subscribe to the **Topic by name** (just like querying a SQL table name). Kafka and the Consumer Group coordinator automatically assign underlying partitions behind the scenes. |
| **Ose Benson** | *How does Kafka decide which Partition receives a specific event, and can Consumers read from follower replicas?* | By default, Producers assign partitions via **round-robin** (if no Key is provided) or **consistent hashing** of the message Key (`customer_id`). Each partition has one designated **Partition Leader** handling reads/writes, while follower replicas sync data for fault tolerance. |
| **Student** | *Who writes the consumer processing logic that might cause Consumer Lag?* | **Data Engineers!** While backend engineers typically build Producers, Data Engineers build and maintain the Consumer ingestion pipelines. Keeping consumer processing fast (and scaling consumer group instances) prevents Consumer Lag. |
| **Student** | *Is Google Cloud Pub/Sub powered by Apache Kafka under the hood?* | While Google Cloud Pub/Sub shares the same publish-subscribe architectural pattern, it is Google's proprietary messaging service. GCP also offers a separate managed service specifically for **Apache Kafka** (*Google Cloud Managed Service for Apache Kafka*). |

---

## Part 9: Hands-On Lab & Demo Guide — Local Docker Kafka & Python Streaming Pipeline

*(Note: Due to webinar time constraints, the live demo was conceptual; below is a complete, step-by-step hands-on lab you can run locally on your laptop using Docker and Python to experience Producers, Topics, Partitions, Offsets, and Consumer Groups in action!)*

### Lab Objective:
Spin up a single-node **Apache Kafka** cluster locally using Docker Compose, create a 3-partition `orders` topic, build a **Python Producer** that streams live e-commerce order events keyed by `customer_id`, and run two **Python Consumers** inside a shared **Consumer Group** to observe automatic partition balancing and offset commits.

---

### Step 1: Create `docker-compose.yml` for Local Kafka (KRaft Mode)
Create a new directory `kafka-playground` and add a `docker-compose.yml` file (using modern Zookeeper-less KRaft mode):

```
mkdir kafka-playground
cd kafka-playground
```

Create `docker-compose.yml`:
```
services:
  kafka:
    image: apache/kafka:3.8.0
    container_name: cde-kafka-broker
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
```

Start the Kafka Broker:
```
docker compose up -d
docker ps   # Confirm `cde-kafka-broker` is running
```

---

### Step 2: Create a Topic (`orders`) with 3 Partitions
Execute the Kafka topic CLI tool inside the container to create an `orders` topic split into **3 partitions**:

```
docker exec -it cde-kafka-broker /opt/kafka/bin/kafka-topics.sh \
  --create \
  --topic orders \
  --partitions 3 \
  --replication-factor 1 \
  --bootstrap-server localhost:9092
```

Verify the topic and its 3 partitions:
```
docker exec -it cde-kafka-broker /opt/kafka/bin/kafka-topics.sh \
  --describe \
  --topic orders \
  --bootstrap-server localhost:9092
```
* **Expected Output:** Displays `PartitionCount: 3` (`Partition: 0`, `Partition: 1`, `Partition: 2`).

---

### Step 3: Install the Python Kafka Client Library
```
pip install confluent-kafka
```

---

### Step 4: Build the Real-Time Event Producer (`producer.py`)
Create `producer.py` to serialize order events to JSON bytes and publish them using `customer_id` as the partition routing key:

```
import json
import time
import random
from confluent_kafka import Producer

conf = {"bootstrap.servers": "localhost:9092"}
producer = Producer(conf)

customers = ["CUST_01", "CUST_02", "CUST_03", "CUST_04"]
items = ["Laptop", "Wireless Mouse", "Mechanical Keyboard", "USB-C Hub", "Monitor"]

def delivery_report(err, msg):
    if err is not None:
        print(f"❌ Delivery failed: {err}")
    else:
        print(
            f"✅ Event Sent | Topic: {msg.topic()} | Partition: {msg.partition()} "
            f"| Offset: {msg.offset()} | Key: {msg.key().decode('utf-8')}"
        )

print("🚀 Starting real-time Order Producer (Press Ctrl+C to stop)...")
order_id = 1000

try:
    while True:
        order_id += 1
        cust_id = random.choice(customers)
        event = {
            "order_id": order_id,
            "customer_id": cust_id,
            "item": random.choice(items),
            "amount": round(random.uniform(25.0, 1500.0), 2),
            "timestamp": time.strftime("%Y-%m-%d %H:%M:%S")
        }

        # Serialize dict to UTF-8 JSON bytes and route by customer_id key
        producer.produce(
            topic="orders",
            key=cust_id.encode("utf-8"),
            value=json.dumps(event).encode("utf-8"),
            callback=delivery_report
        )
        producer.poll(0)
        time.sleep(1.5)

except KeyboardInterrupt:
    print("\n🛑 Stopping Producer...")
finally:
    producer.flush()
```

---

### Step 5: Build the Consumer Group Application (`consumer.py`)
Create `consumer.py` belonging to Consumer Group `"cde-analytics-group"`:

```
import json
from confluent_kafka import Consumer

conf = {
    "bootstrap.servers": "localhost:9092",
    "group.id": "cde-analytics-group",
    "auto.offset.reset": "earliest"   # Start from Offset 0 if no bookmark exists!
}

consumer = Consumer(conf)
consumer.subscribe(["orders"])

print("🎧 Consumer listening to 'orders' topic in group 'cde-analytics-group'...")

try:
    while True:
        msg = consumer.poll(timeout=1.0)
        if msg is None:
            continue
        if msg.error():
            print(f"⚠️ Consumer error: {msg.error()}")
            continue

        # Deserialize bytes back into Python dictionary
        key = msg.key().decode("utf-8") if msg.key() else None
        payload = json.loads(msg.value().decode("utf-8"))

        print(
            f"📥 Consumed | Partition: {msg.partition()} | Offset: {msg.offset()} "
            f"| Key: {key} | Order: {payload}"
        )

except KeyboardInterrupt:
    print("\n🛑 Closing Consumer...")
finally:
    consumer.close()
```

---

### Step 6: Run & Observe Partition Assignment, Rebalancing & Offset Replay!
1. **Terminal 1 — Start Producer:**
   ```
   python producer.py
   ```
   * *Notice:* Every time `CUST_01` places an order, it lands in the **exact same Partition** with an incrementing **Offset** (`0, 1, 2...`).
2. **Terminal 2 — Start Consumer Instance #1:**
   ```
   python consumer.py
   ```
   * *Observation:* Consumer #1 immediately reads all historical messages from Offset `0` across **Partitions 0, 1, and 2**.
3. **Terminal 3 — Start Consumer Instance #2 (Triggering a Rebalance!):**
   ```
   python consumer.py
   ```
   * *Observation:* Kafka triggers a **Consumer Group Rebalance**! Consumer #1 automatically drops one partition, and Consumer #2 takes ownership of that partition—demonstrating parallel load sharing in real time!
4. **Test Offset Replay (Changing Consumer Group ID):**
   * Stop Consumer #2 (`Ctrl+C`), edit `group.id` in `consumer.py` to `"fraud-detection-group"`, and run `python consumer.py`.
   * *Result:* Because `"fraud-detection-group"` has its own independent Offset bookmark, it replays the entire `orders` topic from **Offset 0** without affecting `"cde-analytics-group"`!

---

### Step 7: Clean Up Local Containers
```
docker compose down -v
```