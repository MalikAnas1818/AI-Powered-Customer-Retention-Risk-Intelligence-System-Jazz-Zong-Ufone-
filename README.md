# AI-Powered-Customer-Retention-Risk-Intelligence-System-Jazz-Zong-Ufone-
Layer 1 — Data Ingestion

├── Customer transactions (real-time)

├── Call/usage logs

├── Support tickets

└── Demographics

Layer 2 — UNSUPERVISED ML

├── K-Means Clustering → Customer segments

│   ├── Segment A: High value, low risk

│   ├── Segment B: Medium value, at risk ⚠️

│   └── Segment C: Low value, churning 🚨

└── PCA → Dimension reduction

Layer 3 — SUPERVISED ML (per segment)

├── XGBoost → Churn probability score

├── LSTM → Time-series behavior pattern

└── SHAP → "Kyun yeh churn karega?" explanation

Layer 4 — Action Engine

├── Risk Score < 30% → No action

├── Risk Score 30-70% → Send discount offer

└── Risk Score > 70% → Urgent call + retention deal

Layer 5 — Dashboard (Streamlit/FastAPI)

├── Real-time churn alerts

├── Customer segment visualization

└── Revenue at risk calculator
