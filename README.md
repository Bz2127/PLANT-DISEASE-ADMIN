# 🌱 Plant-AI : Intelligent Crop Recommendation & Disease Detection System

> **Note:** Live deployment on free-tier hosting has expired; full source code, API integration logic, and setup instructions are provided below.

## 📌 Project Overview
**Plant-AI (AgriSense-AI)** is a collaborative full-stack agricultural decision-support system developed during an internship at **ITB Software Incubation Hub (Bahir Dar, Ethiopia)**. It assists smallholder farmers with data-driven crop selection and early plant leaf disease identification.

## 👨‍💻 My Role & Contributions
- **Backend & API Gateway Engineering:** Built the Node.js/Express server to handle image uploads (`multer`, `form-data`) and bridge the frontend with Python machine learning inference services (`.pkl` models).
- **API-Level Safety & Uncertainty Handling:** Implemented a **60% confidence threshold** on the disease detection pipeline—routing low-certainty predictions to an `"Unknown Disease"` fallback to prevent harmful misdiagnoses.
- **Frontend UI Development:** Co-developed responsive user interfaces using **Next.js, TypeScript, and Tailwind CSS** to visualize soil nutrient diagnostics and plant disease alerts cleanly for end users.

## ⚙️ System Highlights
- **Crop Recommendation API:** Evaluates soil parameters (Nitrogen, Phosphorus, Potassium, pH) and climate data (rainfall, temperature) across 22 crop classes (99.55% model accuracy).
- **Disease Detection Pipeline:** Processes leaf imagery across 9 disease categories with built-in confidence filtering (76.82% model accuracy).

## 🛠️ Tech Stack
- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS v4
- **Backend & API Gateway:** Node.js, Express.js, Axios, Form-Data, Multer
- **ML Inference Service:** Python, Scikit-learn / `.pkl` Model Serving
- **Database & Cloud Services:** MySQL (Sequelize ORM), Supabase, Firebase Admin, JWT
