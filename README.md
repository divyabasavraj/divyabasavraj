# Hi, I'm Divya Basavraj

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&repeat=true&pause=1000&color=2DD4BF&center=true&vCenter=true&width=560&lines=Machine+Learning+%26+AI+Engineer+in+the+making;Learning+by+building%2C+one+model+at+a+time;Medical+imaging+%C2%B7+GNNs+%C2%B7+RAG+%C2%B7+forecasting;From+raw+data+to+deployed+models" alt="Typing SVG" />
</div>

<p align="center">
  <img src="assets/knee-mri-pipeline.svg" width="100%" alt="Animated model pipeline: knee MRI slices are scanned, pass through a ConvNeXt CNN and attention pooling, and become probabilities for 12 knee abnormalities" />
</p>

## 🚀 About me

I learn best by building. Most of what I know about machine learning came from picking a real
problem, getting stuck, and working out why. I like taking a project all the way: from messy
data and model training to an app someone can actually use, plus an honest write-up of what
didn't work.

### 💡 What I love working on
- **AI that helps people directly.** Reading knee MRIs, describing the world aloud for blind and
  low-vision users, and other places where a model's output changes someone's day.
- **Deep learning that has to earn its keep.** CNNs, vision-language models and graph neural
  networks, trained on limited compute and judged on held-out data, not on vibes.
- **LLM apps you can trust.** Retrieval with citations, guardrails against prompt injection, and
  evals that run in CI.
- **Turning predictions into decisions.** A forecast is only useful once it becomes a reorder
  point, a launch plan or a clear recommendation.

### 📚 What I'm learning right now
- Medical imaging: working with weak labels, 3D and 2.5D models, and validation that holds up on new data
- Evaluating LLM systems properly: test sets, failure modes, and measuring the guardrails themselves
- Ensembling and experiment design when GPU time is limited
- Shipping models well: APIs, containers and small, fast models that run in the browser

## 🧪 Featured projects

Every project has a held-out test set, a results table and an honest list of what didn't work.

### 🤖 AI engineering: LLM systems you can trust

| Project | What it does | Result |
|---|---|---|
| [**ComplianceCrew**](https://github.com/divyabasavraj/compliance-crew) · [demo](https://huggingface.co/spaces/Divya52/compliance-crew) | Multi-agent review of fintech product docs against RBI digital-lending rules, with cited findings and a measured security layer. Runs on a local Qwen3 | **0.89 recall, 0.76 precision** on held-out docs (mean of 5 runs); 7/8 unseen injection attacks blocked, 0/56 safe docs falsely blocked |
| [**InvoiceLM**](https://github.com/divyabasavraj/invoice-lm) · [model](https://huggingface.co/Divya52/invoicelm-qwen3vl-4b-lora) | A 4B vision-language model I fine-tuned on a laptop (LoRA, MLX) to read Indian GST invoices into validated JSON, with code checking the arithmetic | **73% of invoices fully correct** vs 60% for a 7B model, 3× faster |
| [**PatchPilot**](https://github.com/divyabasavraj/patchpilot) | RAG assistant for Python security advisories: scans a `requirements.txt`, answers with citations, with three guards against prompt injection and evals in CI | **100% citation accuracy**, 94% retrieval recall@5 on live data |
| [**PayCheck**](https://github.com/divyabasavraj/paycheck) | Multi-agent "union rep" for India's gig delivery riders: reads payout screenshots, audits every rupee in plain Python, explains underpayment in Hindi, Kannada or Bengali | Vision read accuracy **91.8% → 97.6%** from code fixes alone; 629 tests |

### 🧠 Deep learning

| Project | What it does | Result |
|---|---|---|
| [**Knee MRI abnormality detection**](https://github.com/divyabasavraj/rsna-knee-mri-abnormality-detection) | RSNA Kaggle competition. A 2.5D CNN with attention pooling reads a full knee MRI study and scores 12 abnormalities, trained on weak labels from radiology reports | **Public LB 0.916 macro AUC** |
| [**Vision Assistant**](https://github.com/divyabasavraj/vision-assistant) · [live](https://vision-assistant-livid.vercel.app) | Walking aid for blind and low-vision users: a YOLO11n I fine-tuned runs in the phone browser and speaks obstacles aloud; a vision-language model answers spoken questions | **mAP50 0.264 → 0.667**, ~5 fps on an iPhone |

### 📊 Data analysis: from data to a decision

| Project | What it does | Result |
|---|---|---|
| [**Q-Commerce Pulse**](https://github.com/divyabasavraj/qcommerce-pulse) · [dashboard](https://divyabasavraj.github.io/qcommerce-pulse/) | Live monitor of ~385k Play Store reviews for Blinkit, Zepto, Instamart and BigBasket, with weekly action lists and monthly decision memos written by CI | Top fix: Zepto refunds (**+0.22★** if halved); 7/8 predictions right |
| [**SolarSchedule**](https://github.com/divyabasavraj/solar-schedule) | Day-ahead solar forecast for a 100 MW plant turned into ₹ decisions under India's tightening grid-deviation rules to 2031 | Deviation loss **₹316 → ₹201 lakh/yr (−36%)** |
| [**LaunchLab Bangalore**](https://github.com/divyabasavraj/launchlab-bangalore) · [live](https://launchlab-bangalore.vercel.app) | Predicts a new Bangalore restaurant's Zomato rating and popularity before launch, with a live marketing brief | Interactive planner with live OpenStreetMap data |

Also: [**ELIF**](https://github.com/divyabasavraj/elif-news) · [live](https://elif-news.vercel.app), the news rewritten so a five-year-old could follow it.

## 🛠️ Tech stack

<div align="center">

### Languages & tools
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQL](https://img.shields.io/badge/sql-%23336791.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

### Machine learning & deep learning
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?style=for-the-badge&logo=pyg&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=for-the-badge)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

### Shipping models
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)

</div>

## 📊 GitHub stats

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=divyabasavraj&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</div>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=divyabasavraj&theme=tokyonight&hide_border=true&layout=compact" alt="Most used languages" />
</div>

## 🎯 Current focus

- 🎙️ Building next: a real-time voice agent for Indian languages
- 🧠 Going deeper on evaluating LLM systems properly and on fine-tuning small models that run locally
- 💼 Open to entry-level **Data Scientist**, **Machine Learning Engineer**, **AI Engineer** and **Data Analyst** roles

## 🤝 Connect with me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/divya-b-008019413)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/divyabasavraj25)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/divyabasavraj)

</div>
