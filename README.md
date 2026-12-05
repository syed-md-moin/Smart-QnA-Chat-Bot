
# Smart QnA Chat Bot

A simple AI-powered question-and-answer chatbot built with Python, Streamlit, LangChain, and Groq.

Smart QnA Chat Bot provides a conversational interface where users can ask questions and receive AI-generated responses. It maintains conversation history during the active session, allowing users to continue a conversation without repeating earlier messages.

## Features

- **AI-powered responses:** Uses Groq's `openai/gpt-oss-20b` model to generate answers.
- **Interactive chat interface:** Ask questions through a simple Streamlit web application.
- **Conversation history:** Displays previous messages and includes them in subsequent model requests during the active session.
- **Python-based implementation:** Uses LangChain to connect the application with the language model.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Web-based chat interface |
| LangChain | Language model integration |
| Groq | Model inference |
| GPT-OSS 20B | Language model used for responses |
| python-dotenv | Loading environment variables |

## Project Structure

```text
Smart-QnA-Chat-Bot/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

- `app.py` — Main application and chat interface.
- `requirements.txt` — Python dependencies.
- `.gitignore` — Files and directories excluded from version control.
- `README.md` — Project documentation.

## Getting Started

Follow these steps to run the project on your local machine.

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or later
- pip
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/syed-md-moin/Smart-QnA-Chat-Bot.git
```

### 2. Navigate to the project directory

```bash
cd Smart-QnA-Chat-Bot
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure your API key

Create a file named `.env` in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your own API key.

The application uses `python-dotenv` to load environment variables from this file. Keep your API key private and never commit your `.env` file to GitHub.

### 6. Run the application

```bash
streamlit run app.py
```

Streamlit will start the application and provide a local URL, usually:

```text
http://localhost:8501
```

Open the URL in your browser to start chatting.

## How It Works

1. The application loads environment variables from the `.env` file.
2. Streamlit initializes the chat interface and conversation history.
3. The user enters a question in the chat input.
4. The question is added to the conversation history.
5. LangChain sends the conversation to the configured Groq model.
6. The generated response is displayed in the chat interface and added to the conversation history.

## Configuration

The language model is configured in `app.py`:

```python
llm = ChatGroq(model="openai/gpt-oss-20b")
```

The model name can be changed to another model supported by the installed Groq integration, subject to availability and API access.


## License

No license is currently specified in the repository. If you plan to distribute or reuse this project, consider adding a license file.

## Author

**Syed Mohammed Moinuddin**

GitHub: [@syed-md-moin](https://github.com/syed-md-moin)

Project: [Smart-QnA-Chat-Bot](https://github.com/syed-md-moin/Smart-QnA-Chat-Bot)
