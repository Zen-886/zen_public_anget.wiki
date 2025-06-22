# Zen_public_agent Wiki

## 📝 Overview

**Zen_public_agent** is a Streamlit-based chatbot web app powered by the OpenAI API.  
Users can input their OpenAI API key, select from multiple models, and interact with the assistant in a simple web UI.


---

## 🚀 Features

- **Simple Web Chat UI**  
  User-friendly chat interface built with Streamlit.

- **Multiple OpenAI Model Support**  
  Easily switch between models like `gpt-4.5-preview`, `gpt-4o`, and more.

- **API Key Management**  
  Enter your OpenAI API key securely in the sidebar or via `.env` file (never stored or exposed).

- **Assistant ID Support**  
  Use custom OpenAI Assistant IDs for specialized conversations (see `pages/A_set_assistant_id.py`).

- **Chat History Export**  
  Download your chat history as a CSV file for analysis or record-keeping (see `pages/A_set_api_key_assistant_id.py`).

- **DevContainer/Docker Support**  
  Ready for containerized development and Codespaces.

---

## 🎯 Benefits

- **Quick Setup**  
  Install and start chatting in minutes.

- **Flexible Usage**  
  Use with or without a `.env` file—API keys can be entered at runtime.

- **Privacy & Security**  
  API keys are never shared or committed.

- **Extensible**  
  Modular codebase for easy feature additions.

- **Exportable Data**  
  Save and review your conversations anytime.

---

## ⚡ Getting Started

1. **Clone the Repository**
   ```sh
   git clone https://github.com/your-username/Zen_public_agent.git
   cd Zen_public_agent
   ```

2. **Install Requirements**
   ```sh
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. **(Optional) Add a `.env` File**
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Run the App**
   ```sh
   streamlit run chatbot.py
   ```

---

## 📁 Main Files

- `chatbot.py` — Main chatbot interface
- `common_utils.py` — Chat history export utilities
- `pages/A_set_assistant_id.py` — Chat with a specified Assistant ID. This is for local use, please don't publish your Openai API key on the Web.
- `pages/A_set_api_key_assistant_id.py` — Chat with both API key and Assistant ID
- `requirements.txt` — Python dependencies

---

## 🔒 Security Notes

- **Never share your API key or Assistant ID publicly.**
- Add `.env` and sensitive files to `.gitignore`.
- Monitor your OpenAI API usage to avoid unexpected charges.
[demo.webm](https://github.com/user-attachments/assets/e2aff46c-adec-480b-a556-2c44a19f567d)


---

## 📚 References

- [Streamlit Documentation](https://docs.streamlit.io/develop/tutorials/chat-and-llm-apps/build-conversational-apps)
- [OpenAI API Reference](https://platform.openai.com/docs/models)

---

For more, see the `README.md` in the repository.