# IntelliPlace — AI-Powered Long Answer Evaluation System

IntelliPlace is an AI-based long-answer grading and adaptive learning platform designed to evaluate descriptive technical answers similarly to human evaluators.

The system combines semantic similarity, rubric-driven concept scoring, Natural Language Inference (NLI), structural analysis, and ensemble meta-model calibration to generate human-aligned evaluation scores.

---

# Problem Statement

Most technical preparation platforms focus mainly on coding challenges and objective questions.

However, real technical interviews also evaluate descriptive understanding of core Computer Science subjects such as:

- Operating Systems
- Database Management Systems
- Computer Networks
- Data Structures

Existing platforms provide learning resources but lack intelligent systems capable of evaluating long-form technical answers like a human examiner.

IntelliPlace attempts to solve this problem using transformer-based NLP and ensemble machine learning.

---

# Core Features

- AI-powered long answer grading
- Semantic understanding using SBERT
- Rubric-based concept evaluation
- NLI contradiction detection
- Structural answer analysis
- Ensemble meta-model calibration
- Human-score alignment
- Adaptive mastery tracking
- Dataset auditing and normalization
- Evaluation benchmarking pipeline

---

# System Architecture

## 1. Semantic Similarity Layer

The system uses Sentence-BERT (SBERT) embeddings to compare student answers with ideal reference explanations.

Model used:
- `all-mpnet-base-v2`

This captures contextual meaning rather than exact keyword overlap.

---

## 2. Concept Detection Engine

Each question contains rubric concepts with weighted explanations.

The engine:
- splits answers into chunks
- matches chunks against rubric concepts
- computes concept-level similarity
- measures concept coverage
- detects weak understanding

---

## 3. NLI Contradiction Layer

The system integrates Natural Language Inference using:

- `cross-encoder/nli-deberta-v3-small`

This helps detect:
- logical contradictions
- fluent but incorrect answers
- semantic hallucinations
- keyword stuffing

---

## 4. Structural Analysis

The engine also evaluates:
- answer completeness
- structural consistency
- answer depth
- response length

---

## 5. Hybrid Scoring Engine

The final engine score combines:
- semantic score
- concept score
- structural score
- coverage ratio
- contradiction ratio

---

## 6. Meta-Model Calibration

A stacked ensemble meta-model further refines scores using engineered features extracted from the evaluation pipeline.

### Models Used

- Random Forest Regressor
- Gradient Boosting Regressor
- Ridge Regression
- Stacking Regressor

The meta-model learns residual corrections between:
- engine-generated scores
- human evaluator scores

---

# Dataset

The dataset contains manually curated technical long-answer responses across multiple Computer Science subjects.

## Subjects Included

- Operating Systems
- Database Management Systems
- Computer Networks
- Data Structures

## Dataset Structure

Each question contains:
- question ID
- subject
- rubric concepts
- weighted explanations
- multiple student answers
- human-assigned scores

---

# Feature Engineering

The meta-model uses multiple engineered features including:

- semantic_score
- concept_score
- structural_score
- concept_max
- concept_min
- concept_std
- coverage_ratio
- contradiction_score
- contradiction_severity
- dominance_score
- consistency_ratio
- weak_signal
- concept_range

---

# Repository Structure

```bash
INTELLIPLACE/
│
├── engine/
│   ├── concept_detection.py
│   ├── scoring.py
│   ├── mastery.py
│   ├── embedding.py
│   └── mastery_vector.py
│
├── frontend/
│   ├── app.py
│   └── intelliplace_evaluation_engine.html
│
├── meta_model/
│   ├── prepare_features.py
│   ├── train.py
│   ├── predict.py
│   ├── validate.py
│   └── interaction_features.py
│
├── scripts/
│   ├── evaluate_engine.py
│   ├── normalize_dataset.py
│   ├── verify_integration.py
│   ├── tune_engine_params.py
│   ├── audit_dataset.py
│   └── diagnose_separation.py
│
├── dataset/
│   ├── intelliplace_dataset.json
│   ├── cn.json
│   ├── dbms.json
│   ├── ds.json
│   └── os.json
│
└── README.md
```

---

# Technologies Used

## NLP & Transformers
- Sentence Transformers
- SBERT
- DeBERTa-v3
- Hugging Face Transformers

## Machine Learning
- Scikit-learn
- Random Forest
- Gradient Boosting
- Ridge Regression
- Ensemble Learning

## Programming
- Python
- NumPy
- Pandas

---

# Evaluation Metrics

The project uses:
- Pearson Correlation
- Spearman Correlation
- Mean Absolute Error (MAE)

These metrics measure alignment between:
- AI-generated scores
- human evaluator scores

---

# Major Challenges Faced

## Semantic Similarity Inflation
Fluent but logically incorrect answers often received high semantic similarity scores.

### Solution
Added NLI-based contradiction detection.

---

## Keyword Stuffing
Answers containing repeated keywords falsely appeared correct.

### Solution
Introduced rubric-based concept scoring.

---

## Dataset Leakage
Repeated score patterns reduced generalization.

### Solution
Implemented dataset auditing and normalization pipelines.

---

## Technical Domain Complexity
General-purpose transformer models struggled with technical explanations.

### Solution
Added concept-weighted scoring and engineered meta-model features.

---

# Future Improvements

- Larger educational datasets
- Domain-specific fine-tuned transformers
- Explainable AI feedback generation
- Real-time adaptive learning analytics
- Multi-domain evaluation support

---

# Author

## Prakhar Gupta

- GitHub: https://github.com/PrakharGupta04
- LinkedIn: https://www.linkedin.com/in/prakhar-gupta-704b81343/

---

# License

This project is intended for educational and research purposes.