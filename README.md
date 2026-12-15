<img width="100%" src="./assets/banner.svg" alt="Akshat Yuvan" />

<div align="center">

<img src="./assets/typing.svg" width="760" alt="typing" />

<a href="https://linkedin.com/in/akshat-yuvan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:akshatyuvan.work@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://orcid.org/0009-0006-8901-168X"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Open%20to-ML%20Engineer%20%C2%B7%20Applied%20Scientist%20%C2%B7%20SDE-F59E0B?style=for-the-badge&logo=rocket&logoColor=white" />

</div>

<br/>

## 🧠 Model card: `akshat-yuvan-v2027`

| Field | Value |
|:--|:--|
| **Architecture** | B.Tech Information Technology · Manipal Institute of Technology · `2023 → 2027` |
| **Pre-training** | Data Structures & Algorithms (C++) · Machine Learning · Data Mining · DBMS · OS |
| **Fine-tuned on** | Agentic AI & RAG · Explainable ML · Computer Vision · Audio Deep Learning · ML Systems |
| **Research** | 2 × first-author papers (Taylor & Francis *Future Science OA*, under review · conference paper) |
| **Known strengths** | Finding data leakage, shortcut learning and real bottlenecks *before* reporting a number |
| **Intended use** | ML Engineer · Applied Scientist · SDE |

<br/>

## 📈 Training log

```text
$ python train.py --model akshat-yuvan

[epoch 01]  Zvolv · Python Engineer Intern ... HR automation shipped
[epoch 02]  TNBC XAI paper · 1st author ...... leakage fixed · AUC 0.89
[epoch 03]  Stock LSTM paper · 1st author .... TSLA MSE −14.9%
[epoch 04]  Amazon ML Challenge 2026 ......... F0.5 0.973 · Top 1000
[epoch 05]  Preprocessing Agent .............. Critic acc 59% → 98%
[epoch 06]  Microsoft AI Unlocked 2026 ....... Top 250 · KaptNotes
[epoch 07]  Harvard HPAIR Asia 2026 .......... selected delegate

✔ val_loss still decreasing · training continues...
```

<br/>

## 📄 Publications

> **Explainable Machine Learning for Triple Negative Breast Cancer Subtype Classification: A Repeated Nested Cross-Validation Study**<br/>
> **A. Yuvan** (first author) · advisor Dr. Krishnaraj Chadaga · *Taylor & Francis, Future Science OA* · `under review`<br/>
> Caught test data leaking into model selection, rebuilt evaluation as 25-fold repeated nested CV, benchmarked 8 classical models vs 8 tabular transformers.

> **Sentiment-Augmented LSTM for Stock Price Prediction: A Retail Investor Protection Perspective**<br/>
> **A. Yuvan** (first author) · advisor Dr. Satyajit Mahapatra · *conference paper* · `in progress`<br/>
> Price-only vs sentiment-augmented stacked LSTMs on NVDA and TSLA over 10 seeds; FinVADER sentiment cut TSLA MSE by 14.9% (NVDA 0.6%).

<br/>

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🤖 [Autonomous Preprocessing Agent](https://github.com/akshatyuvan/autonomous-preprocessing-agent)
6-stage **LangGraph** agent that cleans tabular data. An LLM Critic reviews every step and can force a redo.

`98%` Critic accuracy (vs 59% prompted) · `0.97–1.00` with corrective RAG (p < 0.0001) · eval `794s → 426s`

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/Llama%203.2%20QLoRA-8A2BE2?style=flat-square" /> <img src="https://img.shields.io/badge/ChromaDB%20%2B%20BM25-FF6446?style=flat-square" /> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" />

</td>
<td width="50%" valign="top">

### 🔍 [PCB Defect Detection · Kafka](https://github.com/akshatyuvan/pcb-defect)
Real-time defect detection on **DeepPCB** with Grad-CAM, streamed through a crash-safe 3-partition Kafka pipeline.

Docker image `5GB → 1.02GB` · build `404s → 70s` · stream fuzzing fixed `2` bugs · load test traced the bottleneck to the API worker, not Kafka

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎵 [AI-Generated Music Detection](https://github.com/akshatyuvan/dl-ai-music-forensics)
Cross-generator audit of 4 deep models on **32,112 clips**. Found that real vs AI clips split on sample rate alone.

Closed-set `~0.99 → 0.79` unseen generators (AST) · `0.97` balanced acc. at 64 kbps MP3

<img src="https://img.shields.io/badge/Audio%20Spectrogram%20Transformer-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/torchaudio-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Grad--CAM-6E40C9?style=flat-square" />

</td>
<td width="50%" valign="top">

### 🧬 [Explainable ML for TNBC](https://github.com/akshatyuvan/Breast_Cancer)
First-author paper: **8 classical models vs 8 tabular transformers** on 855 patients, with leakage-free evaluation.

TabPFN ROC-AUC `0.89` · CatBoost `0.85` · 25-fold repeated nested CV

<img src="https://img.shields.io/badge/TabPFN-0EA5E9?style=flat-square" /> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square" /> <img src="https://img.shields.io/badge/SHAP%20%C2%B7%20LIME-6E40C9?style=flat-square" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📝 [KaptNotes](https://github.com/akshatyuvan/KaptNotes)
Tablet app that records lectures while students write; **OCR** turns their handwriting into text for flashcards and quizzes.

🏅 Microsoft AI Unlocked Hackathon 2026 · `Top 250`

<img src="https://img.shields.io/badge/Generative%20AI-10B981?style=flat-square" /> <img src="https://img.shields.io/badge/OCR-3B82F6?style=flat-square" /> <img src="https://img.shields.io/badge/Speech%20Recording-0EA5E9?style=flat-square" />

</td>
<td width="50%" valign="top">

### 🏷️ Business Entity Resolution
Amazon ML Challenge 2026: matched **1.7M businesses to 10M noisy records** across 3 countries with two-stage LightGBM.

macro F0.5 `0.973` · `2.3×10¹³` pairs → `12.1` candidates per entity · recall `90.5% → 97.5%` · `Top 1000`

<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" /> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" /> <img src="https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black" />

</td>
</tr>
</table>

<br/>

## 🛠️ Stack

<div align="center">

**Core**<br/>
<img src="https://skillicons.dev/icons?i=python,cpp,c,mysql&theme=dark" />

**Deep learning & ML**<br/>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" /><br/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" />
<img src="https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge" />
<img src="https://img.shields.io/badge/SHAP%20%C2%B7%20LIME-6E40C9?style=for-the-badge" />
<img src="https://img.shields.io/badge/OCR-3B82F6?style=for-the-badge" />
<img src="https://img.shields.io/badge/librosa-7C3AED?style=for-the-badge" />

**LLMs & agents**<br/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/QLoRA-8A2BE2?style=for-the-badge" />
<img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" />
<img src="https://img.shields.io/badge/Agentic%20RAG-10B981?style=for-the-badge" />

**MLOps & infra**<br/>
<img src="https://skillicons.dev/icons?i=docker,kafka,fastapi,githubactions,git,linux&theme=dark" /><br/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />

</div>

<br/>

## 📜 Certifications

<div align="center">

<img src="https://img.shields.io/badge/DeepLearning.AI-Neural%20Networks%20%26%20Deep%20Learning-FF6F61?style=flat-square" />
<img src="https://img.shields.io/badge/DeepLearning.AI%20%C3%97%20AWS-Generative%20AI%20with%20LLMs-FF9900?style=flat-square" />
<img src="https://img.shields.io/badge/IBM-Python%20for%20Data%20Science%20%26%20AI-052FAD?style=flat-square" />
<img src="https://img.shields.io/badge/IBM-Programming%20in%20C%2B%2B-052FAD?style=flat-square" />

</div>

<br/>

## 🧩 Competitive programming

<div align="center">

*Training set: LeetCode · one batch a day · every accepted solution checkpointed to GitHub*

<a href="https://leetcode.com/u/AkshatYuvan/"><img width="500" src="https://leetcard.jacoblin.cool/AkshatYuvan?theme=dark&font=JetBrains%20Mono&border=0&radius=12&ext=heatmap&colors=1a1b27,2e2a4a,e9d5ff,a78bfa,c084fc,22c55e,f59e0b,ef4444" alt="LeetCode stats" /></a>

<a href="https://github.com/akshatyuvan/leetcode-solutions"><img src="https://img.shields.io/badge/checkpoints-leetcode--solutions-9333EA?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/optimizer-1%20problem%20%2F%20day-DB2777?style=for-the-badge&logo=leetcode&logoColor=white" />
<img src="https://img.shields.io/badge/lang-C%2B%2B-7C3AED?style=for-the-badge&logo=cplusplus&logoColor=white" />

</div>

<br/>

## 🔥 GitHub analytics

<div align="center">

*Commit history as a training curve · one green square per epoch*

<img width="500" src="https://streak-stats.demolab.com?user=akshatyuvan&hide_border=true&border_radius=12&background=1A1B27&ring=9333EA&fire=DB2777&currStreakNum=E9D5FF&sideNums=E9D5FF&currStreakLabel=C084FC&sideLabels=A78BFA&dates=8B8BA7&stroke=3B2F5C" alt="GitHub streak" />

</div>

<br/>

## 📊 Languages

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=akshatyuvan&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&exclude_repo=RosettaX" />

<br/>

<img src="https://komarev.com/ghpvc/?username=akshatyuvan&style=flat-square&color=7C3AED&label=profile+views" />

*Open to ML Engineer, Applied Scientist and SDE roles.*

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:4c1d95,50:9333ea,100:db2777&height=120&section=footer" />
