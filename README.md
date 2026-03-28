🤖 AI Resume Analyzer & LinkedIn Job Scraper


📌 Overview
This project is an AI-powered platform that analyzes resumes and extracts relevant job opportunities using Generative AI techniques.

Built using LLM + RAG (Retrieval-Augmented Generation) for intelligent resume analysis
Provides personalized insights, strengths, weaknesses, and job recommendations
Integrates LinkedIn scraping to fetch real-time job data
Designed as an end-to-end application for job seekers


🚀 Features
📄 Resume Analysis
Generates concise resume summary
Identifies strengths and weaknesses
Provides actionable improvement suggestions
Recommends suitable job roles



🧠 AI-Powered Processing
Uses LangChain for intelligent text chunking
Implements RAG architecture for better context understanding
Utilizes LLM (OpenAI) for generating meaningful insights
Applies FAISS for efficient similarity search


🔍 LinkedIn Job Scraper
Extracts job listings using Selenium automation
Captures:
Job title
Company name
Location
Job description
Job URL
Helps users quickly explore relevant opportunities


🛠 Tech Stack
Languages: Python
Libraries: NumPy, Pandas, PyPDF2
AI/ML: LangChain, OpenAI, FAISS, LLM
Web Scraping: Selenium
Framework: Streamlit
Deployment/Tools: Hugging Face, AWS (basic exposure)


📂 Project Structure
├── app.py                # Main Streamlit application
├── utils/                # Helper functions
├── data/                 # Processed/temporary data
├── requirements.txt      # Dependencies


⚙️ How It Works
User uploads resume (PDF)
Text is extracted using PyPDF2
Content is processed into chunks using LangChain
FAISS creates vector embeddings for similarity search
LLM analyzes data and generates:
Summary
Strengths
Weaknesses
Suggestions
Selenium fetches relevant job listings from LinkedIn


▶️ Run Locally
1. Install dependencies
pip install -r requirements.txt
2. Run the application
streamlit run app.py


💡 My Contributions
Refactored and improved project structure for better readability
Enhanced resume analysis flow for better output clarity
Improved integration between AI modules and UI
Optimized data processing for faster response


📌 Use Case
This project helps:
Job seekers analyze and improve their resumes
Get AI-driven career insights
Discover relevant job opportunities efficiently


🔒 Note
This project is inspired by open-source implementations and enhanced with additional improvements and modifications.