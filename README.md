# 📄 AI Resume Analyser (LangChain + Streamlit)

A Streamlit app that reviews a resume with an LLM. It has two modes:
1. **Match against a job description**: fit score, matching and missing skills, and concrete edits to tailor the resume.
2. **Standalone review**: structure, impact statements, ATS-friendliness and an improvement checklist.

## ✨ Features
- Resume input as **PDF, DOCX or a public URL** (PyPDFLoader, Docx2txtLoader, WebBaseLoader)
- Token budgeting with `tiktoken`, so long resumes are trimmed safely before the LLM call
- Both analysers are also exposed as LangChain `@tool`s, so they can be plugged into an agent
- Clean custom-styled Streamlit UI
- Notebooks showing how it was built: `resume_checker_analyser.ipynb` (prompt + chain) and `resume_analyser_runnables_memory.ipynb` (Runnables + conversation memory)

## 🛠 Tech stack
Python · Streamlit · LangChain (PromptTemplate, Runnables, tools) · `gpt-oss-120b` on **Groq** through the OpenAI-compatible API · tiktoken

## 🚀 Run locally
```bash
git clone https://github.com/yamunah96/resume_anaylser_langchain_project.git
cd resume_anaylser_langchain_project
python -m venv .venv && source .venv/bin/activate
pip install streamlit langchain langchain-openai langchain-community python-dotenv tiktoken pypdf docx2txt beautifulsoup4
echo "GROQ_API_KEY=your-key" > .env
streamlit run app.py
```

## 🔭 Roadmap
- Export the report as PDF
- Score history across resume versions
- Deploy on Streamlit Community Cloud

## 👩‍💻 Author
**Yamuna H**: Python & GenAI Educator · [GitHub](https://github.com/yamunah96) · [LinkedIn](https://www.linkedin.com/in/yamunahgowda/)
