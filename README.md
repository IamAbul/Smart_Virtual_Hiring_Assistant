# 🤖 Smart Virtual Hiring Assistant  

This project implements a **conversational AI-powered Hiring Assistant** designed for HR teams to **filter, evaluate, and summarize candidates**.  
It simulates a **resume parser, skill matcher, interview bot, sentiment analyzer, and candidate summarizer**.  
Built for **Google Colab**, this demo uses mocked GPT-3.5 responses (replaceable with real OpenAI API).  

---

## ✨ Features  
- 📄 **Resume Parsing** – Extracts skills, education, and experience from candidate resumes.  
- 🧩 **Skill Matching** – Matches resumes against predefined **job requirements** using TF-IDF + cosine similarity.  
- 💬 **AI-Powered Interview Simulation** – Asks candidates predefined questions and generates responses (mocked GPT-3.5).  
- 😀 **Sentiment Analysis** – Uses NLTK’s VADER to analyze positivity/neutrality/negativity of responses.  
- 📊 **Candidate Summary** – Auto-generates a structured summary with resume score, skills, responses, and feedback.  
- 🎭 **Adjustable Tone** – HR teams can change feedback tone from **professional** to **friendly**.  

---

## 🛠️ Tech Stack  
- **Python 3**  
- **LangChain** (pipeline structure, mock LLM integration)  
- **NLTK** (sentiment analysis, tokenization)  
- **Scikit-learn** (TF-IDF + cosine similarity)  
- **Flask (simulated)** for HR bot API demo  
- **Pandas & NumPy** for data handling  
- **OpenAI GPT-3.5 (mocked)** – replaceable with real API  

---

## 🚀 Getting Started  

### 1️⃣ Install Dependencies  
```bash
!pip install langchain openai nltk pandas numpy scikit-learn
2️⃣ Import Libraries & Download NLTK Data
import nltk
nltk.download('vader_lexicon')
nltk.download('punkt')
3️⃣ Run the Script in Google Colab
main()
📂 Project Structure
├── smart_virtual_hr.py       # Main script (Colab-friendly)
├── data/
│   ├── resumes.json          # Sample candidate resumes
│   ├── job_requirements.json # Job description with required/optional skills
├── README.md                 # Project documentation

📸 Example Output
Candidate Summary (John Doe)
Candidate Summary: John Doe  
Resume Score: 63.48%  
Education: BS Computer Science, XYZ University  
Experience: 3 years as a Data Engineer at TechCorp, building ETL pipelines.  
Skills: Python, Flask, SQL, Pandas  

Interview Responses:  
Q: Tell me about your experience with Python.  
A: I've worked with Python for 3 years, building web apps with Flask and data pipelines with Pandas.  
Sentiment: Neutral  

Q: What is your greatest strength?  
A: My greatest strength is problem-solving; I enjoy tackling complex challenges with creative solutions.  
Sentiment: Positive  

Feedback: The candidate has relevant skills but may need further evaluation.  
🔮 Future Scope

🔗 Integrate Real GPT-4/GPT-3.5 API for dynamic, human-like interview conversations.

📊 Dashboard for HR Teams (Streamlit/Flask UI).

📑 Automated Resume Ingestion from PDFs/LinkedIn profiles.

🏆 Candidate Ranking based on overall performance.

🌐 Deployment as SaaS Tool for HR companies.

📜 License

Open-source under the MIT License.
