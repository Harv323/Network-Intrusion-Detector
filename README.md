# 🛡️ Network Intrusion Detector

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harv323/Network-Intrusion-Detector/blob/main/Network_Intrusion_Detector.ipynb)

A big-data machine learning pipeline that classifies network connections as **normal** or as one of four attack categories (**DoS, Probe, R2L, U2R**). It's built with **Apache Spark (PySpark MLlib)** and has an interactive **Gradio** web app for analyzing traffic logs.

Built as a solo term project for a Big Data Mining course at Stetson University.

![Web app demo](Repo%20images/demo_ui.png)

---

## The Problem

Security teams have to sort through huge volumes of network traffic to spot attacks hidden among normal activity. This project trains a model to flag malicious connections automatically and puts it behind a simple web interface. An analyst can upload a traffic log and see right away what was flagged and why it matters.

**Why Spark?** The same pipeline runs unchanged on a cluster. It scales from this proof-of-concept dataset (~150K connections) to billions of log records without rewriting the code.

## Dataset

**[NSL-KDD](https://github.com/defcom17/NSL_KDD)** is an improved version of the KDD Cup '99 intrusion detection benchmark.

| Split | Connections |
|-------|-------------|
| Training | 125,973 |
| Test | 22,544 |

Each connection has **41 features** (protocol, service, bytes sent/received, failed logins, error rates, and more). The ~40 specific attack names are grouped into 4 standard categories:

| Category | Meaning | Training examples |
|----------|---------|-------------------|
| Normal | Legitimate traffic | 67,343 |
| **DoS** | Denial of Service: flooding a system so it can't serve users | 45,927 |
| **Probe** | Reconnaissance: scanning for open ports and weaknesses | 11,656 |
| **R2L** | Remote-to-Local: an outsider trying to gain access (e.g., password guessing) | 995 |
| **U2R** | User-to-Root: a user trying to escalate to admin/root | 52 |

The NSL-KDD test set deliberately includes attack types that **never appear in training**, which makes it a realistic and hard test.

## How It Works

```
Raw logs → StringIndexer → VectorAssembler → Random Forest → IndexToString → Prediction
```

1. **StringIndexer** converts text features (protocol, service, flag) to numbers.
2. **VectorAssembler** combines all 41 features into a single feature vector.
3. **RandomForestClassifier** (50 trees, max depth 15) learns to predict the category.
4. **IndexToString** turns the prediction back into a readable label.

The trained model is saved and served through a **Gradio** app where you can:
- **Upload** a traffic log (CSV/TXT in NSL-KDD format), or
- **Load sample traffic** from the test set (100–5,000 connections)

The app returns a summary of flagged connections, a chart of detected traffic by category, and a table of the flagged connections.

## Results

Evaluated on the 22,544-connection test set:

| Metric | Score |
|--------|-------|
| Accuracy | 75.9% |
| Weighted Precision | 81.8% |
| Weighted F1 | 71.6% |
| **Attack detection rate** | **61.2%** |
| **False alarm rate** | **2.6%** |

**Detection rate by category:**

| Category | Correctly identified |
|----------|---------------------|
| Normal | 97.4% |
| DoS | 80.9% |
| Probe | 61.7% |
| R2L | 4.4% |
| U2R | 0.5% |

![Confusion matrix](Repo%20images/confusion_matrix.webp)
![Top 10 features](Repo%20images/feature_importance.png)

### What the results show
- **Low false alarm rate (2.6%).** The model rarely flags legitimate traffic, which matters in a real security operations setting, where alert fatigue is a major problem.
- **Strong on high-volume attacks.** DoS and Probe attacks leave clear statistical patterns (connection counts, error rates) that the model learns well.
- **Weak on R2L and U2R.** These classes are severely underrepresented in training (995 and 52 examples), and many test-set attacks of these types were never seen during training. Most were misclassified as normal. This is a known limitation of NSL-KDD and of supervised models on rare attacks in general.

## Future Improvements
- Address class imbalance with oversampling (e.g., SMOTE) or class weighting to improve R2L/U2R detection
- Add a binary "attack vs. normal" model as a first-pass filter
- Experiment with gradient-boosted trees or anomaly detection for unseen attack types
- Deploy the app permanently to Hugging Face Spaces

## Run It Yourself

1. Click the **Open in Colab** badge at the top.
2. Choose **Runtime → Run all**. The notebook installs the libraries, downloads the dataset, trains the model (~2 minutes) and launches the app.
3. Click the public `gradio.live` link in the last cell's output.
4. *(Optional)* Run the final cell to generate `demo_traffic.csv` for testing the upload feature.

## Tech Stack
**Python** · **PySpark / Spark MLlib** · **Gradio** · **pandas** · **Matplotlib** · **Google Colab**

---

**Caleb Harvey**, B.S. Cybersecurity & BBA Business Analytics, Stetson University
