# 🎓 Academic RAG Agent – Policy & Rule Interpretation Assistant

An AI-powered academic document assistant built using **Retrieval-Augmented Generation (RAG)**. It enables students to upload academic documents, search relevant information, generate document summaries, and ask questions using natural language.

The application retrieves relevant document content and generates context-grounded answers using an LLM, helping users find information from academic materials more efficiently.

## ✨ Features

- **📄 Document Upload:** Admins can upload PDF, DOCX, TXT, CSV, Markdown, and image files.
- **🔍 Intelligent Document Processing:** Extracts text from documents and uses OCR for scanned PDFs and images.
- **🧩 Text Chunking:** Splits extracted content into smaller chunks with overlapping context.
- **🧠 Semantic Search:** Generates embeddings using Sentence Transformers (`all-MiniLM-L6-v2`).
- **💬 AI Question Answering:** Ask questions about uploaded academic documents and receive context-based responses.
- **📚 Source References:** Displays relevant source documents and page numbers with answers.
- **📝 Document Summaries:** Provides summaries of uploaded documents.
- **🔑 Key Term Extraction:** Displays important terms associated with each document.
- **🌐 Multilingual Support:** Supports English, Hindi, Marathi, and mixed-language queries.
- **👥 Role-Based Interface:** Separate Admin and Student interfaces.
- **☁️ Cloud Storage:** Uses Supabase for document storage and database management.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| LLM Integration | OpenRouter API, GPT-4o-mini |
| RAG Framework | LangChain |
| Embeddings | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Database | Supabase |
| Document Processing | pdfplumber, python-docx |
| OCR | Tesseract OCR, Pytesseract |
| Data Processing | Pandas, NumPy |
| Deployment | Streamlit / Docker |

## 🏗️ System Architecture

```text
        Admin / Student
               |
               v
       Streamlit Interface
               |
               v
       Document Processing
               |
       +-------+--------+
       |                |
       v                v
   PDF / DOCX       Images / Text
   Extraction          OCR
       |                |
       +-------+--------+
               |
               v
        Text Cleaning
               |
               v
        Text Chunking
               |
               v
       MiniLM Embeddings
               |
               v
       Supabase Database
       (Documents & Chunks)
               |
               v
        User Question
               |
               v
       Semantic + Keyword
            Search
               |
               v
       Relevant Context
               |
               v
        OpenRouter API
           GPT-4o-mini
               |
               v
       Context-Grounded
            Answer
               |
               v
       Answer + References
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shrutiscoding/academic-rag-agent.git

cd academic-rag-agent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
OPENROUTER_API_KEY=your_openrouter_api_key

SUPABASE_URL=your_supabase_project_url

SUPABASE_KEY=your_supabase_key
```

Replace the placeholder values with your actual credentials.

### 5. Configure Supabase

Set up your Supabase project with the required database tables, document storage bucket, and vector search function used by the application.

Required database components include:
- `admins`
- `documents`
- `document_chunks`
- `match_documents` RPC function

Configure the document storage bucket as `documents`.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## 📂 Project Structure

```text
academic-rag-agent/
│
├── app.py
│   └── Streamlit application and user interface
│
├── rag_engine.py
│   └── Document processing, embeddings,
│       retrieval, and LLM integration
│
├── requirements.txt
│   └── Python dependencies
│
├── .env.example
│   └── Environment variable template
│
├── .gitignore
│   └── Git ignored files
│
├── Dockerfile
│   └── Docker configuration
│
├── render.yaml
│   └── Render deployment configuration
│
├── runtime.txt
│   └── Python runtime configuration
│
└── .devcontainer/
    └── Development container configuration
```

## 🔎 How It Works

1. The Admin uploads academic documents through the Streamlit interface.
2. The system extracts text using document parsers and OCR where required.
3. Extracted text is cleaned and divided into overlapping chunks.
4. The Sentence Transformer model converts chunks into numerical embeddings.
5. Document information, chunks, and embeddings are stored in Supabase.
6. Students enter questions through the chat interface.
7. The system combines semantic retrieval and keyword search to identify relevant content.
8. Retrieved context is passed to GPT-4o-mini through OpenRouter.
9. The assistant generates an answer using the retrieved document context and displays relevant source references.

## 🔐 Environment & Security

- Store API credentials in environment variables.
- Do not commit `.env` files or secret keys to GitHub.
- Configure appropriate Supabase access policies before production deployment.
- Use secure authentication and authorization for production use.

## 🚀 Future Enhancements

- Improved document-level access control.
- Advanced retrieval and reranking techniques.
- More comprehensive document analytics.
- Enhanced multilingual document processing.
- Automated quiz and flashcard generation.
- Improved evaluation of answer accuracy and retrieval quality.

## 👩‍💻 Author

**Shruti Chougale**

- GitHub: [@shrutiscoding](https://github.com/shrutiscoding)
- Project Repository: [Academic RAG Agent](https://github.com/shrutiscoding/academic-rag-agent)

---

⭐ If you find this project useful, consider giving the repository a star!
