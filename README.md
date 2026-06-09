# 🎬 AI-Powered YouTube Video Summarizer

A web application that converts any YouTube video into concise, 
meaningful summaries using AI — saving time and improving content accessibility.

## 🛠️ Tech Stack
- Python
- Streamlit
- Google Gemini LLM API
- YouTube Transcript API

## ✨ Features
- Extracts transcript automatically from any YouTube video URL
- Generates summaries in 3 formats — detailed, bullet points, key takeaways
- Clean and interactive Streamlit web interface
- Reduces manual note-taking for long-form videos

## 🚀 How to Run Locally

1. Clone the repository
   git clone https://github.com/charithasrik/youtube-video-summarizer.git
   cd youtube-video-summarizer

2. Install dependencies
   pip install -r requirements.txt

3. Set up your Gemini API key
   Create a .env file and add:
   GOOGLE_API_KEY=your_api_key_here

4. Run the app
   streamlit run app.py

