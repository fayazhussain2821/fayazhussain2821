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
    <a href="https://fayaz-hussain-syed-tq8teom.gamma.site/"><img src="https://img.shields.io/badge/Portfolio_Site-6C5CE7?style=for-the-badge&logo=safari&logoColor=white" alt="Portfolio"/></a>
    <a href="mailto:fayazhussain2821@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
    <a href="https://github.com/fayazhussain2821"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  </p>

</div>

---

### 💡 Profile

- 🎓 **Academics:** M.Sc. in Artificial Intelligence & Machine Learning at **TU Darmstadt** (Oct 2025–Present) and B.Tech in Computer Science (Artificial Intelligence) from **SVR College of Engineering** (2021–2024).
- 🛠️ **Focus:** Applied Generative AI: multimodal RAG, parameter-efficient fine-tuning (PEFT), LangGraph, MCP, and computer vision pipelines, shipped with FastAPI, pytest, and CI.
- 🎯 **Target:** Seeking a **Working Student (*Werkstudent*)** role in **ML / Applied AI.**

---

### 🛠️ Tech Stack

```
┌─────────────────────────────┬─────────────────────────────────────────────────────────────┐
│ Category                    │ Technologies & Tools                                        │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Languages & Core            │ Python, Bash/Shell, SQL, Git, Linux                         │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ LLMs & RAG                  │ RAG, PEFT, LangGraph, MCP, Hugging Face, Claude Code        │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Computer Vision & ML        │ PyTorch, YOLOv8, PaddleOCR, OpenCV, Scikit-learn            │
├─────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Data, MLOps & Testing       │ pandas, NumPy, SciPy, Qdrant, DuckDB, pytest,               │
│                             │ GitHub Actions CI, FastAPI, Azure                           │
└─────────────────────────────┴─────────────────────────────────────────────────────────────┘
```

<div align="center">
  <br/>
  <img src="https://skillicons.dev/icons?i=py,pytorch,scikitlearn,opencv,fastapi,githubactions,linux,bash,azure,aws,git&perline=11" alt="Tech Stack Icons"/>
</div>

---

### 📌 Featured Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">📚 Multimodal RAG</h4>
      <p align="justify">
        RAG pipeline that parses PDFs with <b>Docling</b>, indexes them in <b>Qdrant</b> and BM25, and answers with citations to the file, page, and section. Runs end to end on real PDFs with a local <b>Qwen</b> model through <b>Ollama</b>. Also includes query routing and sandboxed text-to-SQL on <b>DuckDB</b>, with 568 passing tests.
      </p>
      <p align="center">
        <code>FastAPI</code> · <code>Qdrant</code> · <code>DuckDB</code> · <code>sqlglot</code> · <code>Streamlit</code> · <code>Pytest</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/multimodal-rag"><b>View Repository</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">📄 AI Document Triage</h4>
      <p align="justify">
        Classification step inside a <b>Camunda 8</b> process. A local <b>Qwen2.5</b> model through <b>Ollama</b> labels documents as invoice, complaint, or other, checks the JSON against a schema, and sends low-confidence cases to a human reviewer before routing.
      </p>
      <p align="center">
        <code>Camunda 8</code> · <code>Ollama</code> · <code>Qwen2.5</code> · <code>Python</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/camunda-ai-document-triage"><b>View Repository</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">🚗 Automatic License Plate Recognition</h4>
      <p align="justify">
        End-to-end video ANPR pipeline integrating <b>YOLOv8</b> detection, multi-object tracking, and <b>PaddleOCR</b>. Temporal majority voting removes OCR flicker, and per-country syntax grammars cover <b>Germany, India, and Poland</b>. Packaged as a CLI with <b>GitHub Actions CI</b> and <code>pytest</code>.
      </p>
      <p align="center">
        <code>YOLOv8</code> · <code>PaddleOCR</code> · <code>OpenCV</code> · <code>Pytest</code> · <code>CI/CD</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/Automatic-License-Plate-Recognition"><b>View Repository</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🔬 Medical Q&A Fine-Tuning (PEFT)</h4>
      <p align="justify">
        Controlled study comparing <b>LoRA</b> and <b>4-bit QLoRA</b> on open-source LLMs (TinyLlama-1.1B, GPT-2). Loss-normalized byte metrics for cross-architecture comparison, with a <b>Gradio</b> app and model weights on Hugging Face.
      </p>
      <p align="center">
        <code>PyTorch</code> · <code>PEFT / QLoRA</code> · <code>Transformers</code> · <code>Gradio</code>
      </p>
      <p align="center">
        🔗 <a href="https://github.com/fayazhussain2821/llm-finetuning-medqa"><b>View Repository</b></a>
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
- 🌐 **Languages:** **English** (Full Professional) &nbsp;|&nbsp; **German** (A2, Limited Working) &nbsp;|&nbsp; **Telugu** &nbsp;|&nbsp; **Hindi** &nbsp;|&nbsp; **Urdu**

---

<div align="center">
  <p>
    <b>Let's Connect & Build:</b> &nbsp;
    <a href="mailto:fayazhussain2821@gmail.com">fayazhussain2821@gmail.com</a> &nbsp;•&nbsp; 
    <a href="https://linkedin.com/in/fayaz-hussain-syed2821">LinkedIn Profile</a> &nbsp;•&nbsp;
    <a href="https://fayaz-hussain-syed-tq8teom.gamma.site/">Interactive Portfolio</a>
  </p>
  <sub>© 2026 Fayaz Hussain Syed · Darmstadt, Germany</sub>
</div>
