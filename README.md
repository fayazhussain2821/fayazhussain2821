<div align="center">

  <!-- Main Hero Title & Visual Badge -->
  <h1>Fayaz Hussain Syed</h1>
  
  <p align="center">
    🎓 <b>M.Sc. Artificial Intelligence & Machine Learning</b> @ TU Darmstadt &nbsp;|&nbsp; 🤖 <b>Applied AI & LLM Systems</b> &nbsp;|&nbsp; 📍 Darmstadt, Germany
  </p>

  <!-- Modern Pill Links -->
  <p align="center">
    <a href="./Fayaz_Resume.pdf"><img src="https://img.shields.io/badge/📄_Resume-0055DA?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Resume"/></a>
    <a href="https://linkedin.com/in/fayaz-hussain-syed2821"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="https://fayaz-hussain-syed.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-6C5CE7?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
    <a href="mailto:fayazhussain2821@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>

</div>

---

### 💡 Profile

- 🎓 **Academics:** M.Sc. in Artificial Intelligence & Machine Learning at **TU Darmstadt** (Oct 2025–Present) and B.Tech in Computer Science (Artificial Intelligence) from **SVR Engineering College** (2021–2024).
- 🛠️ **Focus:** Turning AI ideas into tools people can use, with multimodal RAG, LLM fine-tuning, AI agents and computer vision.
- 🎯 **Target:** Seeking a **Working Student (*Werkstudent*)** role in **AI, Machine Learning or Data**, in the Rhein-Main area or remote in Germany.

---

### 🛠️ Tech Stack

```
┌─────────────────────────────┬─────────────────────────────────────────────────────────────┐
│ Category                    │ Technologies & Tools                                        │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Programming                 │ Python, SQL, Bash, Git, Linux                               │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Generative AI & LLMs        │ RAG, AI Agents, LangGraph, MCP, PEFT, LoRA, QLoRA,          │
│                             │ Hugging Face Transformers, LLM Evaluation                   │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Machine Learning & Data     │ PyTorch, scikit-learn, pandas, NumPy, SciPy, OpenCV         │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Backend & MLOps             │ FastAPI, Docker, PostgreSQL, Qdrant, Streamlit, Gradio,     │
│                             │ pytest, GitHub Actions                                      │
└─────────────────────────────┴─────────────────────────────────────────────────────────────┘
```

<div align="center">
  <br/>
  <img src="https://skillicons.dev/icons?i=py,pytorch,scikitlearn,opencv,fastapi,docker,postgres,githubactions,linux,bash,git&perline=11" alt="Tech Stack Icons"/>
</div>

---

### 📌 Featured Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">📚 Multimodal Hybrid RAG</h4>
      <p>
        Chat with a PDF, even when the answer is in a table, a chart or a scanned page. Combines <b>BM25</b> keyword search with <b>ColQwen2</b> visual search in <b>Qdrant</b>, and <b>Qwen2.5-VL</b> writes the answer. Finds a correct page in the top 5 for <b>97.6%</b> of questions on 10 new PDFs, compared with 78.7% for BM25 text search.
      </p>
      <p align="center">
        <code>FastAPI</code> · <code>Qdrant</code> · <code>PostgreSQL</code> · <code>Docker</code> · <code>Streamlit</code>
      </p>
      <p align="center">
        🚀 <a href="https://multimodal-rag-hybrid.streamlit.app"><b>Live App</b></a> &nbsp;|&nbsp; 🔗 <a href="https://github.com/fayazhussain2821/multimodal-hybrid-rag"><b>View Repository</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🔬 LLM Fine-Tuning: LoRA vs QLoRA</h4>
      <p>
        Fine-tuned <b>Qwen2.5-1.5B</b> on medical Q&amp;A with both methods, three training runs each, tested on 1,640 questions. QLoRA made the model <b>48% smaller</b> and used <b>18% less peak GPU memory</b>, with slightly lower quality and about 1.8 times the training time.
      </p>
      <p align="center">
        <code>PyTorch</code> · <code>Transformers</code> · <code>PEFT</code> · <code>QLoRA</code> · <code>Gradio</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/llm-finetuning-medqa"><b>View Repository</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">🏎️ AI Race Engineer (in progress)</h4>
      <p>
        An AI agent that answers Formula 1 tyre and pit-stop questions using real race data. Built with <b>LangGraph</b> and <b>7 MCP tools</b>; the calculations run in Python, not in the LLM. Tested against <b>115 real pit stops</b> from three 2024 races, without using future data.
      </p>
      <p align="center">
        <code>LangGraph</code> · <code>MCP</code> · <code>FastF1</code> · <code>SciPy</code> · <code>pytest</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/AI_Race_Engineer"><b>View Repository</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">☁️ Point Cloud Generation</h4>
      <p>
        Group project at <b>TU Darmstadt</b>, still running. Designed and trained two <b>PointTransformerV3</b> variants with cross-attention for flow matching. Raised the average classifier accuracy of generated 2D shapes from 81.9% to <b>98.0%</b> compared with the base model.
      </p>
      <p align="center">
        <code>PyTorch</code> · <code>Flow Matching</code> · <code>PointTransformerV3</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/Point-Cloud-Generation/tree/cross-attention"><b>View Repository</b></a>
      </p>
    </td>
  </tr>
</table>

---

### 📜 Certifications, Coursework & Languages

- 🔷 **Microsoft Certified:** Azure AI Fundamentals (`AI-900`)
- 🔶 **AWS Academy Graduate:** AWS Machine Learning Foundations & AWS Cloud Foundations
- 🔵 **IBM:** Artificial Intelligence Fundamentals
- 📚 **TU Darmstadt Relevant Coursework:** Deep Learning, Natural Language Processing (NLP), Computer Vision, Multimodal AI, Robot Learning
- 🌐 **Languages:** **English** (Full Professional) &nbsp;|&nbsp; **German** (A2) &nbsp;|&nbsp; **Telugu** &nbsp;|&nbsp; **Hindi** &nbsp;|&nbsp; **Urdu**

---

<div align="center">
  <p>
    <b>Let's Connect & Build:</b> &nbsp;
    <a href="mailto:fayazhussain2821@gmail.com">fayazhussain2821@gmail.com</a> &nbsp;•&nbsp; 
    <a href="https://linkedin.com/in/fayaz-hussain-syed2821">LinkedIn Profile</a> &nbsp;•&nbsp;
    <a href="https://fayaz-hussain-syed.vercel.app/">Portfolio</a>
  </p>
  <sub>© 2026 Fayaz Hussain Syed · Darmstadt, Germany</sub>
</div>
