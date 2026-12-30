<div align="center">

<img src="./hero.svg" width="100%" alt="Guruprasad Sateesh Mopagar: Python, Machine Learning, Generative AI">

[![GitHub](https://img.shields.io/badge/GitHub-GuruprasadMopagar-0b1020?style=for-the-badge&logo=github)](https://github.com/GuruprasadMopagar)
![Location](https://img.shields.io/badge/Bengaluru-India-0f766e?style=for-the-badge)
![Open](https://img.shields.io/badge/Open_to-AI%2FML_%26_GenAI_roles-6d28d9?style=for-the-badge)

</div>

## 🧬 `profile.load()`

```python
guruprasad = {
    "degree":    "B.E. Computer Science and Engineering",
    "college":   "Karavali Institute of Technology, Mangalore (2026)",
    "based_in":  "Bengaluru, India",
    "codes_in":  ["Python", "SQL"],
    "exploring": ["Machine Learning", "Deep Learning", "NLP"],
    "curious":   ["LLMs", "RAG", "LangChain", "Embeddings", "Vector DBs"],
    "goal":      "Generative AI Engineer",
}
```

## 🔎 Retrieved: my projects

<sub>Click a result to expand it.</sub>

<details open>
<summary><b>📄 Result #1 · AI-Powered Pitch Deck Analyzer</b>: reads a startup deck and questions its claims</summary>
<br>

- Extracts PDF text with PyMuPDF, with a Tesseract OCR fallback
- Chunks and embeds text, then retrieves with FAISS
- Extracts 7 business fields
- Evaluates Team, Market, Traction and Clarity
- Flags unsupported claims, missing information and inconsistencies
- Runs scoring and claim checking in parallel
- Streamlit dashboard with analysis and comparison pages

![Python](https://img.shields.io/badge/Python-1e1b4b?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-1e1b4b?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1e1b4b?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-1e1b4b?style=flat-square) ![OpenRouter](https://img.shields.io/badge/OpenRouter-1e1b4b?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-1e1b4b?style=flat-square) ![PyMuPDF](https://img.shields.io/badge/PyMuPDF-1e1b4b?style=flat-square) ![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-1e1b4b?style=flat-square)

</details>

```mermaid
flowchart LR
    A[📄 Pitch deck] --> B[PyMuPDF / OCR] --> C[Chunk + embed] --> D[(FAISS)]
    D --> E[Extract 7 fields]
    E --> F[⚖️ Score]
    E --> G[🕵️ Check claims]
    F --> H[📊 Dashboard]
    G --> H
```

<details open>
<summary><b>📄 Result #2 · AI-Powered Resume Analyzer & Job Matcher</b>: scores a resume against a job and shows the skill gaps</summary>
<br>

- Reads PDF resumes with PyMuPDF and DOCX resumes with python-docx
- Takes the job description as text
- Uses four dedicated prompts: resume, job, matching, improvement
- Returns a match percentage with matched, partially matched and missing skills
- Highlights strengths, weaknesses, resume improvements and ATS tips
- Parses structured JSON responses, including ones wrapped in code fences
- Handles missing inputs, unsupported formats, empty extraction and API errors

![Python](https://img.shields.io/badge/Python-1e1b4b?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-1e1b4b?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1e1b4b?style=flat-square) ![OpenRouter](https://img.shields.io/badge/OpenRouter-1e1b4b?style=flat-square) ![NVIDIA Nemotron](https://img.shields.io/badge/NVIDIA_Nemotron-1e1b4b?style=flat-square) ![PyMuPDF](https://img.shields.io/badge/PyMuPDF-1e1b4b?style=flat-square) ![python-docx](https://img.shields.io/badge/python--docx-1e1b4b?style=flat-square)

</details>

```mermaid
flowchart LR
    R[📄 Resume<br>PDF / DOCX] --> T[Text extraction] --> A[🧑 Resume prompt]
    J[💼 Job description] --> B[📋 Job prompt]
    A --> M[🎯 Matching prompt]
    B --> M
    M --> S[📊 Match score]
    M --> I[✨ Improvement prompt]
    S --> UI[🖥️ Streamlit results]
    I --> UI
```

| Match score | 80 and above | 60 to 79 | 40 to 59 | Below 40 |
|---|---|---|---|---|
| **Category** | 🟢 Excellent | 🔵 Good | 🟡 Moderate | 🔴 Low |

<details open>
<summary><b>📄 Result #3 · MNIST Handwritten Digit Classification</b>: reads digits 0 to 9 with three neural networks compared</summary>
<br>

- Dataset: 70,000 grayscale 28×28 images (60,000 training, 10,000 testing)
- Checked missing values, normalized pixels to 0 to 1, reshaped images and encoded labels
- Visualized digit samples with Matplotlib and Seaborn
- Built and compared a Perceptron, an ANN and a CNN
- Used Dropout (0.5) in the CNN to reduce overfitting

![Python](https://img.shields.io/badge/Python-1e1b4b?style=flat-square) ![TensorFlow](https://img.shields.io/badge/TensorFlow-1e1b4b?style=flat-square) ![Keras](https://img.shields.io/badge/Keras-1e1b4b?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-1e1b4b?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-1e1b4b?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-1e1b4b?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-1e1b4b?style=flat-square) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1e1b4b?style=flat-square)

</details>

```mermaid
flowchart LR
    A[✍️ 28×28 image] --> B[Conv 32 + ReLU] --> C[Max pool] --> D[Conv 64 + ReLU] --> E[Max pool]
    E --> F[Flatten] --> G[Dense 128] --> H[Dropout 0.5] --> I[Softmax 10] --> J[🔢 Digit]
```

| Model | Architecture | Accuracy |
|---|---|---|
| Perceptron | Flatten → Dense 10 | 90.79% |
| ANN | Flatten → 128 → 64 → 10 | 97.34% |
| **CNN** 🏆 | 2 × (Conv + Pool) → 128 → 10 | **99.11%** (validation) |

<details>
<summary><b>📄 Result #4 · Customer Shopping Behaviour Analysis</b>: turns shopping data into business insights</summary>
<br>

- Analyzes customer behaviour and shopping patterns
- Uses Pandas, NumPy and SQL
- Interactive Power BI dashboards

![Python](https://img.shields.io/badge/Python-1e1b4b?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-1e1b4b?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-1e1b4b?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-1e1b4b?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-1e1b4b?style=flat-square) ![Power BI](https://img.shields.io/badge/Power_BI-1e1b4b?style=flat-square)

</details>

**🧪 On the workbench:** SQL Revision Lab, an interactive SQL practice platform for data interview preparation.

## 🧠 My stack, by layer

| Layer | Tools |
|---|---|
| 🖥️ **Interface** | Streamlit · Power BI |
| 🤖 **LLM & agents** | LangChain · LangGraph · OpenRouter · RAG |
| 🧲 **Retrieval** | FAISS · Hugging Face Embeddings · PyMuPDF · python-docx · Tesseract OCR |
| 📐 **ML & NLP** | TensorFlow · Keras · Scikit-learn · Machine Learning · Deep Learning · NLP |
| 📊 **Data** | SQL · Pandas · NumPy · Matplotlib · Seaborn |
| 🔧 **Foundation** | Python · Git · GitHub · uv · VS Code |

## 📡 Live signals

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=GuruprasadMopagar&show_icons=true&theme=radical&hide_border=true" alt="GitHub statistics">
<img width="49%" src="https://streak-stats.demolab.com?user=GuruprasadMopagar&theme=radical&hide_border=true" alt="Contribution streak">

</div>

## 🛰️ Next epoch

- [ ] Stronger Machine Learning and Deep Learning foundations
- [ ] Better LLM applications with RAG
- [ ] Agentic workflows with LangGraph
- [ ] Sharper Python, SQL and problem-solving

---

<div align="center">

**`> end of context.`** Want the rest? [Explore my repositories](https://github.com/GuruprasadMopagar?tab=repositories).

</div>
