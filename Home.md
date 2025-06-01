# **LUMA Health – Multi-Modal Healthcare Assistant**

Welcome to the official **Wiki** for **LUMA Health**, a next-gen AI-powered healthcare assistant designed to handle text, speech, and medical images — all in a secure, scalable, and modular setup.

> 🎯 Built to bridge real-world medical challenges with applied AI.

---

##  What is LUMA Health?

LUMA Health is a full-stack, containerized application developed to assist healthcare professionals and patients using **multi-modal interaction**:

- 📄 **Text-based consultation**
- 🧠 **Medical image processing**
- 🎙️ **Voice transcription and synthesis**

Deployed on **Azure App Service** and powered by a **FastAPI backend**, LUMA Health provides a futuristic UI with real-time interactions backed by production-grade logic.

---

## 🧩 Key Features

### 💚 **Multi-Modal Interaction**
- ✅ Chat with AI  
- ✅ Upload & analyze medical images (e.g., skin lesions)  
- ✅ Voice input/output using ElevenLabs  

### 🎨 **Frontend**
- ✅ Glassmorphism theme  
- ✅ Mobile-responsive Tailwind-based UI  
- ✅ File upload, preview & results visualization  

### 🔐 **Backend**
- ✅ FastAPI + Modular service design  
- ✅ Cookie-based session management  
- ✅ Audio cleanup via background threads  
- ✅ CORS-enabled for local + prod use  
- ✅ Scalable via Docker on Azure  

---

## 🛠️ Tech Stack

| Layer      | Tech                                |
|------------|-------------------------------------|
| Frontend   | HTML, Tailwind CSS                  |
| Backend    | Python (FastAPI), Tesseract OCR     |
| Voice AI   | ElevenLabs                          |
| Database   | -    |
| Deployment | Docker, Azure App Service           |

---

## 📁 Project Structure

```plaintext
Luma-Health/
│
├── .github/workflows/         # GitHub Actions config (CI/CD etc.)
├── agents/                    # Likely for autonomous agents (chatbots, etc.)
├── data/                      # Static or input data storage
├── sample_images/            # Sample images for testing/visuals
├── uploads/                  # User uploads storage
│
├── .gitignore                # Files to ignore in git
├── Dockerfile                # For containerization
├── LICENSE                   # Project license
├── README.md                 # Project overview & instructions
│
├── app.py                    # Main app entrypoint (likely Flask/FastAPI/etc.)
├── config.py                 # Configs (API keys, settings)
├── ingest_rag_data.py        # Script to ingest data for RAG (Retrieval-Augmented Generation)
├── requirements.txt          # Python dependencies

