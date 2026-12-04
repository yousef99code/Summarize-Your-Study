
# Summarize-Your-Study





# Smart Study Models (`smart-study-models`)

**Built by Youssef Madin | تم البناء بواسطة يوسف مدين**

An intelligent academic synthesis platform and Python AI pipeline that transforms complex lectures, PDFs, and Word documents into deep, exam-ready study guides featuring structured comparison tables, concept breakdowns, reversed-Arabic PDF repair, and automated numeric fact-checking.

## Repository Files

| File | Description |
| :--- | :--- |
| **`Smart_Study_Models.ipynb`** | Executed Jupyter Notebook containing the complete preprocessing, Arabic RTL repair, model synthesis, and verification pipeline. |
| **`text_processor.py`** | Modular Python module for PDF/DOCX extraction, Unicode normalization, reversed-Arabic repair, and paragraph-aware chunking. |
| **`model_pipeline.py`** | Core Gemini AI synthesis engine, numeric integrity audit (`verify_numeric_integrity`), and Word (`.docx`) exporter. |
| **`index.html`** | Standalone zero-dependency Web Application (ready for GitHub Pages) with client-side PDF/DOCX parsing and PDF/Word export. |
| **`requirements.txt`** | Python package dependencies required to run the notebook and backend scripts. |

## Quick Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/smart-study-models.git
   cd smart-study-models
   ```

2. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Jupyter Notebook or Python Pipeline:**
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   jupyter notebook Smart_Study_Models.ipynb
   ```
