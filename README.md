# Zerodha AI Chatbot 🤖

## 📌 Project Overview

The **Zerodha AI Chatbot** is an AI-powered question-answering system designed to provide users with information about Zerodha, an Indian stockbroking company.

The chatbot uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from Zerodha documents and generate accurate, context-based responses using a language model.

It is designed to answer questions based only on the information available in the uploaded Zerodha documents.

## 🎯 Project Objectives

- Develop an AI-powered chatbot for Zerodha.
- Extract information from PDF documents.
- Retrieve relevant information using semantic search.
- Generate human-like answers using an LLM.
- Reduce incorrect or unrelated responses by using document-based information.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **PyMuPDF** – Extract text from PDF documents.
- **Pandas** – Data handling.
- **Sentence Transformers** – Generate text embeddings.
- **MiniLM (all-MiniLM-L6-v2)** – Semantic search embeddings.
- **Qwen 2.5 (1.5B Instruct)** – AI text generation model.
- **PyTorch** – Deep learning framework.
- **Transformers** – Load and run the language model.
- **ReportLab** – Generate PDF documents.

## ⚙️ How It Works

1. **PDF Document Upload:** Upload Zerodha-related PDF documents.
2. **Text Extraction:** Extract textual information from the uploaded PDFs using PyMuPDF.
3. **Text Chunking:** Divide extracted text into smaller chunks for information retrieval.
4. **Embedding Generation:** Convert document text into numerical vectors using Sentence Transformers.
5. **Semantic Search:** Find the most relevant document information based on the user's question.
6. **AI Response Generation:** Pass the retrieved information to the Qwen language model.
7. **Answer Output:** Generate a short response based on the retrieved Zerodha information.

## 📂 Project Structure

```text
Zerodha-AI-Chatbot/
│
├── zerodha_chatboot.ipynb
│   └── Main chatbot implementation
│
├── Zerodha_Company_Profile.pdf
│   └── Zerodha information document
│
├── zerodha_data.json
│   └── Extracted document data
│
└── README.md
    └── Project documentation
```

## 📦 Installation

Install the required Python libraries:

```bash
pip install pymupdf
pip install pandas
pip install numpy
pip install sentence-transformers
pip install transformers
pip install torch
pip install reportlab
pip install scikit-learn
```

## ▶️ How to Run

1. Download or clone this repository.
2. Open the project in Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Run the notebook cells in sequential order.
5. Upload the Zerodha PDF document when prompted.
6. Wait for the embedding model and Qwen language model to load.
7. Start asking questions to the chatbot.

## 💬 Example Interaction

```text
You: Who is the founder of Zerodha?

Zerodha bot: [Generates an answer using
the retrieved Zerodha document information.]

You: What services does Zerodha provide?

Zerodha bot: [Generates an answer using
the relevant document information.]

You: exit

Zerodha bot: Goodbye! Have a great day.
```

## ✨ Key Features

- PDF-based knowledge extraction.
- Semantic information retrieval.
- AI-powered question answering.
- Context-based response generation.
- Uses an instruction-following language model.
- Reduces hallucinations through document-based answering.
- Interactive command-line chatbot.

## 🚀 Future Improvements

- Develop a web-based chatbot interface using Flask.
- Add support for multiple PDF documents.
- Implement conversation history.
- Improve document retrieval accuracy.
- Add a user-friendly interface.
- Deploy the chatbot online.

## 👨‍💻 Author

Developed as an AI and Machine Learning project using Python, NLP, Semantic Search, and Large Language Models.

## 📄 License

This project is intended for educational and learning purposes.
