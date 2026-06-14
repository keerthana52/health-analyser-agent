# Health Analyser Agent

A Streamlit web application that analyzes blood work reports using LangChain and Groq LLM. The app extracts blood test values, identifies abnormalities, and provides personalized Indian diet recommendations.

## Features

- 📊 **Blood Work Analysis**: Extracts and classifies test values (HIGH, LOW, NORMAL)
- 🏥 **Health Summary**: Provides simple explanations of health conditions
- 🍛 **Indian Diet Plans**: Recommends foods based on blood work results
- 🚀 **Real-time Analysis**: Uses Groq LLM for fast, accurate responses

## Prerequisites

- Python 3.11+
- Groq API Key (free tier available at https://console.groq.com)

## Setup

### 1. Clone the Repository
```bash
git clone https://github.com/keerthana52/health-analyser-agent.git
cd health-analyser-agent
```

### 2. Create Virtual Environment
```powershell
# Activate the venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies
```powershell
uv sync
```

### 4. Configure API Keys
```powershell
# Copy the example file
copy .env.example .env

# Edit .env and add your API keys
# GROQ_API_KEY=your-key-here
```

Get your free Groq API key from: https://console.groq.com/keys

### 5. Run the App
```powershell
streamlit run 2.health_analysis/streamlit_app/app.py
```

The app will open at `http://localhost:8501`

## Usage

1. Paste your blood work report in the left panel
2. Click **Analyze**
3. View health summary and diet recommendations on the right

## Project Structure

```
.
├── 2.health_analysis/
│   ├── streamlit_app/
│   │   └── app.py              # Main Streamlit app
│   ├── heath_analysis.ipynb    # Analysis notebook
│   └── blood_work.txt          # Sample blood report
├── llm_calling_notebook/       # LLM integration examples
├── main.py                     # Entry point
├── pyproject.toml              # Dependencies
└── README.md                   # This file
```

## Technologies Used

- **Streamlit**: Web UI framework
- **LangChain**: LLM framework
- **Groq**: Fast inference API
- **Python**: Programming language

## Environment Variables

See `.env.example` for required environment variables:
- `GOOGLE_API_KEY`: Google Generative AI key (optional)
- `GROQ_API_KEY`: Groq API key (required)

## Troubleshooting

**Import errors?**
- Ensure virtual environment is activated
- Run `uv sync` to install all dependencies

**API quota exceeded?**
- Groq free tier has rate limits
- Wait a minute and try again

**Streamlit not found?**
- Virtual environment not activated
- Run: `.\.venv\Scripts\Activate.ps1`

## Future Improvements

- [ ] Support for multiple blood work formats
- [ ] PDF upload functionality
- [ ] Historical analysis tracking
- [ ] Multiple diet preferences (vegan, low-sodium, etc.)

## License

MIT License - feel free to use this project for educational purposes.

## Author

Keerthana
