📊 Local Data Analysis Assistant

A local AI-powered data analysis tool built with LangChain, Ollama (Llama3), Pandas, and Streamlit. Upload a dataset, visualize it, and ask questions in natural language — no APIs required.

🚀 Features 📁 Upload any CSV file 📋 Instant data preview & summary 📊 Auto EDA (statistics, missing values) 📈 Interactive charts (bar, line, scatter) 💬 Ask questions in plain English 🧠 LLM generates & runs pandas code 🔒 Fully local (runs with Ollama) 🧠 How It Works User asks a question LLM generates pandas code Code is executed safely Result is returned + explained 🗂️ Structure ├── app.py # Streamlit UI :contentReference[oaicite:0]{index=0} ├── agent.py # LLM logic ├── superstore.csv # Sample dataset ├── cleaned_superstore.csv └── eda_script.py # Data cleaning & EDA :contentReference[oaicite:1]{index=1} ⚙️ Setup pip install pandas matplotlib streamlit langchain langchain-ollama

Install & run Ollama:

ollama run llama3 ▶️ Run streamlit run app.py 💬 Example Queries "Which region has highest sales?" "Average profit by category" "Sales trend over time" ⚠️ Note

Uses eval() for code execution with restricted scope — safe for local use, but not production-ready.

⭐ Summary

A simple but powerful local AI data analyst that:

Understands natural language Writes pandas code Generates insights instantly
