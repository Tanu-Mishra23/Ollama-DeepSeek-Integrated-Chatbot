# Ollama + DeepSeek Chatbot

A modern Streamlit-based chatbot application that combines the power of local Ollama models with cloud-based DeepSeek API, providing flexible AI conversation capabilities with chat history management.

## 🚀 Features

- **Multiple AI Models**: Choose from various Ollama models and DeepSeek API
- **Chat History**: Automatic saving and management of conversation history
- **Search Functionality**: Search through saved conversations
- **Model Selection**: Switch between different AI models on the fly
- **Responsive UI**: Clean, modern interface with sidebar navigation
- **Session Persistence**: Conversations are saved during your session

## 🛠️ Available Models

### Local Ollama Models
- **Llama 3.2 1B** - Fast and lightweight
- **Llama 3.1 8B** - Better performance and understanding
- **DeepSeek Coder 1.3B** - Specialized for coding tasks (lightweight)
- **DeepSeek Coder 6.7B** - Advanced coding assistance (powerful)

### Cloud Models
- **DeepSeek API** - Cloud-based model with latest capabilities

## 📋 Prerequisites

- Python 3.7+
- Ollama installed and running locally
- DeepSeek API key (optional, for cloud features)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ollama-deepseek-chatbot
   ```

2. **Install required packages**
   ```bash
   pip install streamlit ollama openai
   ```

3. **Install and setup Ollama**
   - Download and install Ollama from [ollama.ai](https://ollama.ai)
   - Pull the required models:
   ```bash
   ollama pull llama3.2:1b
   ollama pull llama3.1:8b
   ollama pull deepseek-coder:1.3b
   ollama pull deepseek-coder:6.7b
   ```

4. **Set up DeepSeek API (Optional)**
   - Get your API key from [DeepSeek](https://platform.deepseek.com)
   - Set environment variable:
   ```bash
   export DEEPSEEK_API_KEY="your-api-key-here"
   ```

## 🚀 Usage

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Access the chatbot**
   - Open your browser to `http://localhost:8501`
   - Select your preferred model from the sidebar
   - Start chatting!

## 💡 How to Use

### Basic Chat
- Type your message in the input box at the bottom
- Press Enter or click send to get AI responses
- Switch models anytime using the sidebar dropdown

### Chat Management
- **New Chat**: Click "➕ New Chat" to start fresh
- **Search Chats**: Use the search box to find specific conversations
- **Recent Chats**: Access your last 5 conversations from the sidebar

### Model Selection
- **Fast Models**: Use Llama 3.2 1B or DeepSeek Coder 1.3B for quick responses
- **Better Models**: Use Llama 3.1 8B or DeepSeek Coder 6.7B for more detailed responses
- **Cloud Model**: Use DeepSeek API for latest capabilities (requires API key)

## 🏗️ Project Structure

```
ollama-deepseek-chatbot/
├── app.py              # Main Streamlit application
├── README.md           # This file
└── requirements.txt    # Python dependencies (create this)
```

## 📦 Dependencies

Create a `requirements.txt` file with:
```
streamlit>=1.28.0
ollama>=0.1.0
openai>=1.0.0
```

## ⚙️ Configuration

### Environment Variables
- `DEEPSEEK_API_KEY`: Your DeepSeek API key (optional)

### Model Configuration
The application comes pre-configured with popular models. You can modify the `model_options` dictionary in the code to add or remove models.

## 🔍 Features in Detail

### Chat History
- Conversations are automatically saved during your session
- Each chat gets a title based on the first message
- Access recent chats from the sidebar

### Search Functionality
- Search through saved chat titles
- Quick access to relevant conversations
- Shows up to 3 matching results

### Error Handling
- Graceful handling of API errors
- Missing API key warnings
- Model availability checks

## 🐛 Troubleshooting

### Common Issues

1. **Ollama models not found**
   - Ensure Ollama is running: `ollama serve`
   - Pull required models: `ollama pull <model-name>`

2. **DeepSeek API not working**
   - Check if API key is set correctly
   - Verify API key is valid and has credits

3. **Streamlit issues**
   - Clear cache: `streamlit cache clear`
   - Restart the application

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Ollama](https://ollama.ai) for local AI model serving
- [DeepSeek](https://deepseek.com) for powerful cloud AI capabilities
- [Streamlit](https://streamlit.io) for the amazing web framework

## 📞 Support

If you encounter any issues or have questions:
1. Check the troubleshooting section
2. Create an issue on GitHub
3. Review the documentation of dependencies

---

**Happy Chatting! 🤖💬**