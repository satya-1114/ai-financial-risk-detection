
# 🔍 AI Financial Risk Detection & Intelligent Audit Assistant

An intelligent financial transaction analysis system that identifies potentially risky transactions by analyzing **transaction amount, vendor familiarity, and transaction timing**.

The system provides an interactive **Streamlit dashboard** for uploading transaction data, detecting anomalies, understanding risk factors, and generating audit reports.

## 🚀 Features

* 📂 Upload transaction data through CSV
* 🧠 Analyze normal transaction behavior
* 🚨 Detect potentially suspicious transactions
* 📊 Calculate transaction risk scores
* 🟢🟡🔴 Classify transactions by risk level
* 💡 Generate explanations for detected risks
* 📈 Visualize transaction and risk statistics
* 📄 Download audit reports as CSV
* 🤖 Generate an overall audit risk summary
* 🔎 Identify high-risk vendors and transactions

## 🏗️ System Architecture

```text
Transaction CSV
      │
      ▼
┌───────────────────┐
│   Data Processing │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│  Behavior Agent   │
│                   │
│ • Avg. amount     │
│ • Common vendors  │
│ • Common hours    │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ Detection Agent   │
│                   │
│ • Amount anomaly  │
│ • Vendor anomaly  │
│ • Time anomaly    │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ Explanation Agent │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ Streamlit         │
│ Dashboard         │
└───────────────────┘
```

## ⚙️ How It Works

The system establishes a behavioral baseline from the available transaction data and checks each transaction against that baseline.

### 1. Transaction Amount

Transactions significantly higher than the average transaction amount receive additional risk points.

### 2. Vendor Familiarity

The system identifies frequently used vendors. Transactions involving unfamiliar vendors receive additional risk points.

### 3. Transaction Timing

Transactions occurring during unusual hours are treated as potentially suspicious.

### 4. Risk Score

The individual risk factors are combined into an overall score.

```text
Risk Score =
Amount Risk +
Vendor Risk +
Time Risk
```

## 📊 Risk Classification

| Risk Score | Risk Level   |
| ---------- | ------------ |
| 0–39       | 🟢 Normal    |
| 40–69      | 🟡 Moderate  |
| 70+        | 🔴 High Risk |

## 📁 Project Structure

```text
ai-financial-risk-detection/
│
├── agents/
│   ├── behavior_agent.py
│   ├── detection_agent.py
│   └── explanation_agent.py
│
├── data/
│   └── transactions.csv
│
├── app.py
├── requirements.txt
└── README.md
```

### `app.py`

The main Streamlit application responsible for:

* CSV upload
* Data processing
* Agent execution
* Dashboard generation
* Risk visualization
* Audit summary
* Report download

### `agents/behavior_agent.py`

Analyzes transaction history and identifies:

* Average transaction amount
* Frequently used vendors
* Common transaction hours

### `agents/detection_agent.py`

Calculates risk scores based on behavioral deviations and identifies potentially anomalous transactions.

### `agents/explanation_agent.py`

Converts detected risk factors into human-readable explanations.

### `data/transactions.csv`

Contains sample transaction data for testing the application.

## 🛠️ Tech Stack

* **Python**
* **Streamlit**
* **Pandas**
* **NumPy**
* **Modular Agent Architecture**
* **Rule-Based Anomaly Detection**

## 📋 Input Dataset

The uploaded CSV should contain the following columns:

| Column   | Description               | Example               |
| -------- | ------------------------- | --------------------- |
| `Date`   | Transaction date and time | `2026-05-01 14:30:00` |
| `Vendor` | Vendor or merchant name   | `Amazon`              |
| `Amount` | Transaction amount        | `12500`               |

Example:

```csv
Date,Vendor,Amount
2026-05-01 10:30:00,Amazon,1200
2026-05-01 14:15:00,Flipkart,2500
2026-05-02 11:20:00,Amazon,1800
2026-05-02 02:45:00,Unknown Vendor,25000
```

## 💻 Installation

### Clone the Repository

```bash
git clone https://github.com/satya-1114/ai-financial-risk-detection.git
cd ai-financial-risk-detection
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🖥️ Application Workflow

```text
Upload Transaction Data
          ↓
Data Preprocessing
          ↓
Behavior Analysis
          ↓
Risk Scoring
          ↓
Anomaly Detection
          ↓
Risk Explanation
          ↓
Dashboard Visualization
          ↓
Audit Summary
          ↓
Download Report
```

## 📊 Dashboard

The dashboard provides insights including:

* Total transactions analyzed
* Number of detected anomalies
* Risk distribution
* High-risk transactions
* High-risk vendors
* Transaction-level risk scores
* Risk explanations
* Overall audit recommendation

## 🎯 Use Cases

This project can be used as a prototype for:

* Financial transaction monitoring
* Internal audit assistance
* Expense monitoring
* Vendor risk analysis
* Suspicious transaction screening
* Fraud-risk identification
* Audit prioritization

## ⚠️ Limitations

This is currently a **prototype system** and should not be treated as a production fraud-detection solution.

The current implementation:

* Uses rule-based anomaly detection
* Does not use a trained machine-learning model
* Uses manually defined risk thresholds
* Uses transaction history to establish behavioral patterns
* Does not connect to real banking systems
* Does not confirm whether a transaction is fraudulent

A flagged transaction should therefore be treated as a **candidate for human review**, not confirmed fraud.

## 🔮 Future Enhancements

Future versions could include:

### 🤖 Machine Learning

* Isolation Forest
* One-Class SVM
* Autoencoders
* Random Forest
* XGBoost
* Advanced anomaly detection models

### 🧠 Advanced Behavioral Profiling

* Individual spending profiles
* Transaction frequency analysis
* Location-based behavior
* Spending category analysis
* Vendor relationship modeling

### 📡 Real-Time Monitoring

Implement real-time transaction processing and automatic suspicious-transaction alerts.

### 🔔 Automated Notifications

Support notifications through:

* Email
* SMS
* Slack
* Web notifications

### 🗄️ Database Integration

Replace CSV storage with:

* PostgreSQL
* MySQL
* MongoDB

### ☁️ Deployment

Deploy using:

* Streamlit Community Cloud
* Docker
* AWS
* Azure
* Google Cloud

## 🔬 Project Objective

The goal of this project is to demonstrate how **behavioral analysis and automated anomaly detection** can assist financial auditing.

Instead of manually reviewing every transaction, the system prioritizes transactions that significantly deviate from established behavioral patterns.

## 📌 Example

A user's normal behavior may look like:

```text
Vendor: Amazon
Amount: ₹1,000 – ₹5,000
Time: 9 AM – 8 PM
```

A transaction such as:

```text
Vendor: Unknown Vendor
Amount: ₹50,000
Time: 2:30 AM
```

deviates from multiple behavioral patterns.

The system therefore assigns a higher risk score and prioritizes the transaction for audit review.

## ⚠️ Disclaimer

This project is intended for **educational, research, and prototype purposes**.

It does not provide financial advice, guarantee fraud detection, or replace professional financial auditors or compliance teams.

## 👨‍💻 Author

**Satyanarayana Annamneedi**

B.Tech – Computer Science Engineering

GitHub: https://github.com/satya-1114
