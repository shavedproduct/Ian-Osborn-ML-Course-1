# 🚀 Lab 11: Machine Learning Model Deployment as an API

**Author:** Ian Osborn  
**Course:** ITAI Machine Learning  
**Notebook File:** [`L11_Osborn_Ian_ITAI1378.ipynb`](./L11_Osborn_Ian_ITAI1378.ipynb)  

---

## 🎯 Purpose & Objectives

Lab 11 focuses on bridging the gap between model development and production by wrapping a trained Machine Learning model inside a RESTful Web API service.

---

## 🔬 Methodology & Architecture

1. **Model Persistence:**
   * Serialized trained ML pipeline models using `joblib` / `pickle` to produce standalone binary artifacts.

2. **API Endpoint Development:**
   * Constructed lightweight REST API routes (using FastAPI / Flask) to handle incoming JSON prediction payloads.
   * Built payload validation schemas to ensure input data features match expected model parameters.

3. **Prediction & Response Pipeline:**
   * Designed low-latency request parsing, feature transform applying, and JSON formatted prediction return.

---

## 📊 Key Learnings & Takeaways

* **Decoupling ML Logic:** Keeping data preprocessing and model inference logic modular makes API endpoints easy to maintain and scale.
* **Production Readiness:** API validation prevents malformed requests from breaking model execution at runtime.
