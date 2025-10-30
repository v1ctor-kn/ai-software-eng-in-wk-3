
### **1. Short Answer Questions**

---

#### **Q1: Explain the primary differences between TensorFlow and PyTorch. When would you choose one over the other?**

**Answer:**
TensorFlow and PyTorch are both powerful deep learning frameworks, but they differ in design philosophy and ecosystem focus.

| Aspect                | TensorFlow                                                                                          | PyTorch                                                                         |
| --------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Computation Graph** | Originally used static computation graphs (TF1.x), but TF2.x introduced eager execution by default. | Uses dynamic computation graphs, which are intuitive and Pythonic.              |
| **Ease of Debugging** | More structured but slightly less flexible; better for production pipelines.                        | Easier to debug and prototype due to step-by-step execution.                    |
| **Deployment Tools**  | Strong ecosystem for deployment — TensorFlow Serving, TensorFlow Lite, and TensorFlow.js.           | Supports ONNX export and TorchServe for deployment but mainly research-focused. |
| **Community Use**     | Widely used in industry and large-scale applications.                                               | Dominant in academic research and rapid experimentation.                        |

**When to choose:**

* Choose **PyTorch** for research, experimentation, and when rapid prototyping or intuitive debugging is important.
* Choose **TensorFlow** for large-scale, production-oriented projects where deployment, model serving, and mobile/edge optimization are priorities.

---

#### **Q2: Describe two use cases for Jupyter Notebooks in AI development.**

**Answer:**

1. **Exploratory Data Analysis (EDA):**
   Jupyter allows interactive visualization of datasets, making it easy to clean, transform, and analyze data with tools like pandas, matplotlib, and seaborn.

2. **Model Development and Experimentation:**
   Researchers and engineers can prototype models cell by cell, monitor results instantly, and visualize training curves — ideal for documenting and sharing reproducible experiments.

---

#### **Q3: How does spaCy enhance NLP tasks compared to basic Python string operations?**

**Answer:**
spaCy provides **linguistically informed, token-based processing**, far beyond what basic string manipulation can achieve.

* It performs **tokenization, part-of-speech tagging, dependency parsing, and named entity recognition (NER)** efficiently.
* Basic Python string operations (like `.split()` or regex) treat text as raw sequences without linguistic context, while spaCy provides **syntactic and semantic understanding**, improving tasks like entity extraction, sentiment analysis, and text classification.

---

### **2. Comparative Analysis — Scikit-learn vs. TensorFlow**

| **Criteria**                  | **Scikit-learn**                                                                                                 | **TensorFlow**                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Target Applications**       | Focuses on **classical machine learning** algorithms (e.g., decision trees, SVMs, logistic regression, k-means). | Designed for **deep learning and neural networks**, including CNNs, RNNs, and Transformers.       |
| **Ease of Use for Beginners** | Very easy to learn and consistent API (`fit()`, `predict()`, `score()`). Excellent documentation.                | Slightly steeper learning curve, though `tf.keras` simplifies usage for beginners.                |
| **Community Support**         | Mature, stable library with strong academic and educational use.                                                 | Large, active community with continuous updates and deep learning tutorials. Supported by Google. |

**Summary:**

* Use **Scikit-learn** for smaller datasets and classical ML tasks.
* Use **TensorFlow** for deep learning and large-scale, production-ready models.

---

1. Ethical Considerations
Potential Biases
🧩 MNIST Model

Data Bias: The MNIST dataset primarily contains digits written by U.S. Census Bureau employees and American students. It lacks diversity in handwriting styles, languages, and age groups. As a result, the model might underperform on handwriting from people outside that demographic or on digits written with unusual strokes.

Algorithmic Bias: If trained only on the original MNIST without augmentation, the model becomes sensitive to rotations, scaling, or lighting changes — unfairly favoring “neater” digits similar to the training data.

Deployment Risk: If used in grading systems or form automation, misclassifications could disproportionately affect users whose handwriting differs from the dataset’s norm.

💬 Amazon Reviews (spaCy NLP Task)

Text Bias: Review datasets often reflect cultural and linguistic biases (e.g., use of slang or sarcasm). Words like “sick” or “crazy good” might be misinterpreted as negative, even when positive in context.

Sentiment Bias: The rule-based sentiment system relies on a small lexicon of “positive” and “negative” words. This can skew results toward extremes and miss neutral or context-dependent sentiment.

Representation Bias: Reviews from certain regions, genders, or product categories may be overrepresented, affecting the perceived sentiment distribution.

Bias Mitigation Techniques
Using TensorFlow Fairness Indicators (for MNIST)

Purpose: Provides dashboards to visualize and compare model performance (accuracy, precision, recall) across user-defined subgroups.

Mitigation Workflow:

Slice the MNIST test data into groups (e.g., digits with different stroke thickness, brightness levels, or augmentation variants).

Use Fairness Indicators to measure disparities in performance across these slices.

Retrain or rebalance the model (e.g., augment data with rotations, blurring, or thickness variations) to reduce unfair differences.

Using spaCy’s Rule-Based Systems (for Reviews)

Purpose: spaCy allows developers to create deterministic patterns and lexicons to identify biases or missing coverage in text processing.

Mitigation Workflow:

Expand the sentiment lexicon with context-aware word lists (e.g., include slang, emojis, negation handling).

Add custom rules to detect negations (“not good” → negative) and intensifiers (“very good” → stronger positive).

Periodically evaluate model outputs against diverse, human-annotated samples to monitor bias trends.# ai-software-eng-in-wk-3
