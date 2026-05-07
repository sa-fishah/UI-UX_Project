# UI-UX_Project

## About the Project
MaintIQ is an AI-powered maintenance support tool designed for engineers in Aviation, Manufacturing, and Mining sectors. It uses a BERT + SimCSE model fine-tuned on domain-specific data to retrieve and rank the most relevant past cases from a knowledge base. Engineers describe a fault in plain language and receive ranked recommendations with confidence scores to support faster, more informed decisions.

## System Architecture
The system follows a three-layer structure:

Frontend — React dashboard with real-time data visualisation (screens: Recommendation Engine, Live Monitoring, Feedback Analytics, Model Management, Settings)
Backend — Python FastAPI server handling query intake and routing to the AI engine
AI / Inference Layer — BERT + SimCSE model computing cosine similarity between the fault description and knowledge base entries, returning top-K results
Data Layer — Domain-specific case repository (Aviation, Manufacturing, Mining) with feedback storage for retraining
Feedback Loop — Accept / Modify / Reject signals from engineers feed back into model retraining via the Model Management screen


H## ow to Run Locally

Local deployment only — not hosted online.


Clone the repository
Follow the setup instructions in README.md (environment setup and run instructions are included)
Start the FastAPI backend server
Launch the React frontend
Access the dashboard and input a fault description to get ranked recommendations


Deployment
TypeDetailsLocalBackend and AI model on a local facility server. Demonstrated latency of 42ms. Suitable for air-gapped environments.Cloud (Conceptual)Backend on AWS/Azure, model on inference endpoint, knowledge base in managed DB. Enables multi-site access.HybridLocal inference for speed/security + cloud sync for aggregated metrics and model management.

Tech Stack

Frontend: React
Backend: Python, FastAPI
AI Model: BERT + SimCSE (semantic similarity)
Domains Covered: Aviation, Manufacturing, Mining
