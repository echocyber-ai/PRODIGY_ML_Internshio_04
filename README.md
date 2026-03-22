# Generative AI Chatbot: General Health & Safety Assistant

## 📌 Project Overview
This project involves the development of a conversational AI agent designed to answer general health queries. The core focus of this task is **Prompt Engineering** and the implementation of strict **Safety Guardrails**. This ensures the Large Language Model (LLM) provides helpful, empathetic information without crossing the critical boundary into dispensing unauthorized or harmful medical advice.

## 🛠️ Tech Stack
* **Language:** Python
* **Generative AI Model:** Google Gemini API (Dynamic Model Selection)
* **SDK:** `google-generativeai`
* **Core Concepts:** Prompt Engineering, System Prompts, Context Windows, Temperature Tuning, API Authentication.

## 🔬 Methodology
1. **API Integration & Dynamic Routing:** Established a secure connection to the Google Generative AI API. Implemented a dynamic model selection algorithm to automatically fetch the most current, supported text-generation model, preventing backend versioning errors.
2. **Prompt Engineering:** Designed a comprehensive `System Prompt` that establishes the AI's persona as an empathetic, cautious medical assistant.
3. **Safety Guardrails Implementation:** Hardcoded strict behavioral boundaries into the system prompt to explicitly prevent the model from:
   * Formally diagnosing users.
   * Recommending specific medication dosages.
   * Failing to recommend emergency services for severe symptom descriptions.
4. **Model Tuning:** Adjusted the model's `temperature` parameter to a low setting (0.2) to prioritize factual, deterministic, and highly structured responses over creative variation.

## 💡 Key Insights & Results
* **Emergency Override Success:** During testing, the model successfully recognized life-threatening symptom inputs (e.g., crushing chest pain/arm numbness) and immediately halted general explanations to forcefully advise seeking emergency medical attention.
* **Disclaimer Consistency:** The prompt engineering successfully forced the model to consistently apply "for educational purposes only" disclaimers when discussing general health or medications (e.g., paracetamol).

## 👩‍💻 Author
**Eshaal Hammad**
* **Email:** eshaalhammad234@gmail.com
