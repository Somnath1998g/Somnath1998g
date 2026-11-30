<!-- Profile README for: Somnath1998g -->

<h1 align="center">Hi, I'm Somnath Ghosh 👋</h1>
<p align="center">
  <b>AI Software Engineer</b> • GenAI &amp; Agentic RAG • LLM Fine-Tuning • Computer Vision • Medical Imaging
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/somnath-ghosh-02099a251/">LinkedIn</a> •
  <a href="mailto:somnath1998g@gmail.com">Email</a> •
  <a href="https://drive.google.com/file/d/1IXfoN621WmOoYBQwbKBBkcPZGmWjRWuV/view?usp=sharing">Resume</a> •
  <a href="https://portfolio-somnath-62p8.onrender.com/#contact">Portfolio</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Somnath1998g&label=Profile%20Views&style=flat" alt="profile views" />
</p>

---

## 🚀 About Me
AI/ML Engineer with **3.5 years of applied experience** (including 1 year of research and industry internships), building end-to-end **Generative AI, Agentic RAG, Computer Vision and Medical Imaging** systems for healthcare and surgical robotics.

- 🤖 Built a **LangGraph agentic RAG assistant** with hybrid retrieval (FAISS + BM25 + RRF) and grounded-response validation: **task success 78% → 90%**, **hallucinations 8% → 3%**
- 🩺 Led a **real-time medical video segmentation** pipeline (**94.4% Dice**) deployed on **NVIDIA Jetson with TensorRT at 25 FPS**
- 🫀 Built **3D anatomical reconstruction** from multi-view medical images (**85% Surface Dice**)
- 🖼️ Compared **SRGAN, VAE and Diffusion** models for medical image super-resolution (**0.95 SSIM**)
- ⚖️ Fine-tuned **Qwen3-8B with QLoRA** for legal summarization (**+33% ROUGE-2**)

**Highlights:**
- 🎓 M.Tech (IIT Madras): Industrial Mathematics & Scientific Computing
- 🏆 GATE (Math) AIR 413 • CSIR NET (Math) AIR 68

---

## 🧰 Tech Stack
**Languages:** Python, R, C, C++, SQL  
**ML / DL:** PyTorch, TensorFlow, scikit-learn, Pandas, NumPy, PyTorch Geometric  
**GenAI & Agents:** LLMs, Hugging Face Transformers, OpenAI API, Prompt Engineering, LoRA / QLoRA / PEFT / SFT, RAG, GraphRAG, Multi-Agent Systems, Tool Calling, MCP, LangChain, LangGraph, Pydantic  
**Retrieval:** Embeddings, Sentence Transformers, FAISS, BM25, RRF, Hybrid Retrieval, Cross-Encoder Re-ranking, Knowledge Graphs  
**Computer Vision:** YOLOv8, U-Net, EfficientNet, OpenCV, Semantic Segmentation, 3D Reconstruction, Multi-View Geometry, Medical Image Analysis  
**Cloud & DevOps:** AWS (Bedrock, Bedrock Agents, Knowledge Bases, Guardrails, SageMaker, EC2, S3), Azure ML, Docker, CI/CD, FastAPI, Streamlit  
**MLOps & Observability:** MLflow, LangSmith, RAGAS, Evidently AI, OpenTelemetry, Model Registry & Monitoring  
**Deployment:** ONNX, ONNX Runtime, TensorRT, NVIDIA Jetson, CUDA

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/NVIDIA%20TensorRT-76B900?style=flat&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white" />
</p>

---

## 🌟 Featured Projects

### 🤖 SurgiRAG: Agentic Hybrid RAG for Laparoscopic Surgery Logs
LangGraph workflow (Router → Hybrid Retrieval → Python Analytics → Answer → Validator → Query Rewrite) for grounded QA over surgery event logs.
- Hybrid retrieval with **FAISS + BM25 + RRF** and metadata filtering; Pydantic structured outputs for routing and validation
- Deterministic Python analytics for durations, aggregations and comparisons
- Evaluated with **RAGAS + LangSmith** (faithfulness, answer correctness, tool-call accuracy)
- Repo: https://github.com/Somnath1998g/SurgiRAG-Agentic-Assistant

### ⚖️ LegalMind: Qwen3-8B QLoRA + Hybrid RAG for Legal Judgments
End-to-end Legal NLP pipeline over **7,973 Indian & UK judgments** with leakage-safe splits.
- Fine-tuned **Qwen3-8B** with 4-bit NF4 **QLoRA / PEFT / SFT** (only ~0.53% params trained): **~33% ROUGE-2 gain**
- Hybrid RAG with FAISS, BM25, RRF and cross-encoder re-ranking over 170K+ chunks: **96.7% Recall@5**, 0.914 nDCG@10
- Repo: https://github.com/Somnath1998g/LegalMind-Qwen3-Hybrid-RAG

### 🌐 Production-Ready AI Agent ChatBot with Real-Time Web Search
Configurable conversational agent with **LangGraph / LangChain**, **FastAPI** backend, **Streamlit** UI, Groq / OpenAI models and Tavily web search.
- Repo: https://github.com/Somnath1998g/Production-Ready-AI-Agent-ChatBot-with-Real-Time-Web-Search

### 🧠 Brain MRI Tumor Segmentation
End-to-end medical image segmentation with **PyTorch**, **ResNeXt50-U-Net**, Albumentations augmentation, BCE + Dice loss and **MLflow** experiment tracking.
- Repo: https://github.com/Somnath1998g/brain-segmentation

### 🔗 Heterogeneous GNN for User–Event Link Prediction
**PyTorch Geometric + GraphSAGE** over 100K+ users, 349K+ events and 1.5M+ interactions: **0.9585 Test ROC-AUC**.
- Repo: https://github.com/Somnath1998g/Hetero-GNN-link-prediction

**More projects:** [Legal Summarization with LLaMA-2 QLoRA](https://github.com/Somnath1998g/Legal-GenAI-RAG-Enhanced-Legal-Judgement-Summarization-using-LLaMA-2-QLoRA) • [Nutrition RAG Pipeline](https://github.com/Somnath1998g/nutrition-rag-pipeline) • [LangGraph Projects](https://github.com/Somnath1998g/LANGGRAPH_PROJECTS) • [Laparoscopic Surgery RAG Assistant](https://github.com/Somnath1998g/laparoscopic-surgery-rag-assistant)

---

## 💼 Experience
**AI Software Engineer @ Meril (Merai Newage)** · Jun 2024 – Present
- **Agentic RAG Assistant for Clinical Data Analytics:** LangGraph agentic RAG with Router, Retriever, Analytics, Validator and Query-Rewriter nodes; Recall@5 88% → 95%, task success 78% → 90%, hallucinations 8% → 3%, latency 8.2 s → 5.4 s
- **Real-Time Medical Video Segmentation on Edge Devices:** U-Net + EfficientNet-B0 (94.38% Dice, 89.38% IoU); ONNX → TensorRT FP16 on NVIDIA Jetson at ~25 FPS, 46% smaller model
- **3D Anatomical Reconstruction from Multi-View Medical Images:** camera calibration, two-view triangulation, reprojection-error optimization and VTK meshing (85% Surface Dice)
- **Medical Image Super-Resolution:** SRGAN vs VAE vs DDPM (30–33 dB PSNR, 0.95 SSIM)

**ML Intern @ Pinaca Technology** · Jul 2023 – Mar 2024: relation extraction from text using GNNs + LLMs  
**ML Intern @ IIT Bhilai** · May 2023 – Jul 2023: heterogeneous GNN event recommendation (0.9585 ROC-AUC)

---

## 📈 GitHub Stats
<p align="center">
  <a href="https://github.com/Somnath1998g">
    <img height="165" src="https://github-readme-stats.vercel.app/api?username=Somnath1998g&show_icons=true&rank_icon=github&cache_seconds=86400&v=1" />
  </a>
  <a href="https://github.com/Somnath1998g">
    <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Somnath1998g&layout=compact&cache_seconds=86400&v=1" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Somnath1998g">
    <img src="https://github-readme-streak-stats-eight.vercel.app/?user=Somnath1998g&cache_seconds=86400&v=1" />
  </a>
</p>

---

## 🤝 Contact
- LinkedIn: https://www.linkedin.com/in/somnath-ghosh-02099a251/
- Email: somnath1998g@gmail.com
- Resume: https://drive.google.com/file/d/1IXfoN621WmOoYBQwbKBBkcPZGmWjRWuV/view?usp=sharing
- Portfolio: https://portfolio-somnath-62p8.onrender.com/#contact

<p align="center">
  ⭐ Thanks for visiting! I'm open to AI/ML • GenAI • Computer Vision roles and collaborations.
</p>
