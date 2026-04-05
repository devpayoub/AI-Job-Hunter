# Primo - AI Job Hunter

Primo is an AI-powered job application assistant designed to automate and perfect the modern job hunt. Powered by **Google Gemini AI** and **Flask**, this tool can effortlessly dissect your CV, match you with real-time job openings via SerpApi, and magically draft personalized cover letters and structured job application answers.

## Features

- ✨ **Smart CV Parsing**: Upload your CV (PDF or DOCX), and Gemini will extract professional skills, education, experience, and custom search keywords.
- 🎯 **Real-Time Job Indexing**: Uses extracted CV data combined with live web-scraping to deliver relevant job listings.
- ✉️ **Custom Cover Letters**: Select a vacancy and click "Cover Letter" to generate a highly tailored, professional letter bridging your exact experience with the role's demands.
- 💡 **Application Q&A Generator**: Got a tricky pre-screening question? Provide the prompt, and Gemini curates a comprehensive answer leveraging your work history.
- 🌐 **Localization & Scaling**: Features dynamic translation toggles for multiple languages (English, German, Russian, Polish).
- 💎 **Premium Glassmorphism UI**: High-end responsive UI interface using dark glass themes, vibrant violet-to-blue gradients, animated spinners, and modern `Outfit` typography.

## Tech Stack
- **Backend:** Python, Flask server, Werkzeug
- **AI Integration:** Google Generative AI SDK (Gemini API)
- **Data Gathering:** SerpApi (for live job vacancies)
- **Document Processing:** PyPDF2 (for PDFs), python-docx (for Words)
- **Frontend:** Vanilla HTML/CSS with zero-dependency CSS Glass templates

## Pre-requisites

Before starting, ensure you have:
1. Python 3.8+ installed.
2. A free [Google Gemini API Key](https://aistudio.google.com/app/apikey)
3. A free [SerpApi Key](https://serpapi.com/) for sweeping live jobs

## Screenshots

- **Upload CV Interface**  
  ![Upload CV Interface](images/image%20copy%202.png)

- **CV Selected for Extraction**  
  ![CV Selected for Extraction](images/image%20copy%203.png)

- **Manual Job Search**  
  ![Manual Job Search](images/image%20copy%204.png)

- **Live Job Results**  
  ![Live Job Results](images/image%20copy%205.png)

- **Generating Cover Letter**  
  ![Generating Cover Letter](images/image%20copy.png)

- **Completed Cover Letter**  
  ![Completed Cover Letter](images/image.png)

## How to Install and Run Locally

1. **Clone or Download the Repository:**
   ```bash
   # inside your preferred directory
   cd ai-job-hunter
   ```

2. **Setup the Environment Variables:**
   Create a new `.env` file at the root of the project with your API credentials:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   SERPAPI_KEY=your_serpapi_api_key_here
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the Application:**
   ```bash
   python app.py
   ```
   *The server will start on `http://127.0.0.1:5000` or `http://0.0.0.0:5000`.*

## License & Author
Created and maintained by [@devpayoub](https://github.com/devpayoub)
