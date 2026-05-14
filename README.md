<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Interview Assistant</title>
</head>
<body>

    <h1>🎙️ AI Interview Assistant</h1>

    <p>
        AI Interview Assistant is a voice-based mock interview platform that helps users practice technical and HR interviews using Artificial Intelligence.
    </p>

    <hr>

    <h2>📌 Project Overview</h2>

    <p>
        This project simulates a real interview experience where an AI interviewer asks questions based on the selected subject.
        Users can answer using their microphone, and the system processes the interview conversationally.
    </p>

    <h3>Main Features</h3>

    <ul>
        <li>Voice-based AI interviewer</li>
        <li>Real-time audio streaming</li>
        <li>Multiple interview subjects</li>
        <li>Microphone recording support</li>
        <li>AI-generated interview questions</li>
        <li>Interactive and responsive UI</li>
        <li>Feedback and score system</li>
    </ul>

    <hr>

    <h2>🛠️ Technologies Used</h2>

    <h3>Frontend</h3>
    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
        <li>Tailwind CSS</li>
    </ul>

    <h3>Backend</h3>
    <ul>
        <li>Python</li>
        <li>Flask</li>
        <li>Flask-CORS</li>
    </ul>

    <h3>AI & APIs</h3>
    <ul>
        <li>Google Gemini 2.5 Flash</li>
        <li>LangChain</li>
        <li>LangGraph</li>
        <li>Murf AI Text-to-Speech API</li>
    </ul>

    <hr>

    <h2>📂 Project Structure</h2>

<pre>
AI-Interview-Assistant/
│
├── index.html
├── index.js
├── app.py
├── .env
└── README.html
</pre>

    <hr>

    <h2>⚙️ How It Works</h2>

    <ol>
        <li>User selects an interview topic.</li>
        <li>Frontend sends request to Flask backend.</li>
        <li>Gemini AI generates interview questions.</li>
        <li>Murf AI converts questions into voice.</li>
        <li>User records answer using microphone.</li>
        <li>System continues interview conversationally.</li>
        <li>Final feedback and score are generated.</li>
    </ol>

    <hr>

    <h2>📚 Available Subjects</h2>

    <ul>
        <li>Python</li>
        <li>HTML</li>
        <li>CSS</li>
        <li>English</li>
        <li>Generative AI</li>
        <li>Self Introduction</li>
    </ul>

    <hr>

    <h2>🚀 Setup Instructions</h2>

    <h3>1. Clone Repository</h3>

<pre>
git clone https://github.com/your-username/AI-Interview-Assistant.git
cd AI-Interview-Assistant
</pre>

    <h3>2. Install Dependencies</h3>

<pre>
pip install flask flask-cors python-dotenv langchain langgraph requests
</pre>

    <h3>3. Add API Keys</h3>

    <p>Create a <b>.env</b> file and add:</p>

<pre>
GOOGLE_API_KEY=your_google_api_key
MURF_API_KEY=your_murf_api_key
</pre>

    <h3>4. Run Backend</h3>

<pre>
python app.py
</pre>

    <h3>5. Open Frontend</h3>

    <p>
        Open <b>index.html</b> in your browser.
    </p>

    <hr>

    <h2>📸 Future Improvements</h2>

    <ul>
        <li>Speech-to-text integration</li>
        <li>Database support</li>
        <li>User authentication</li>
        <li>Interview history tracking</li>
        <li>Performance analytics dashboard</li>
        <li>Deployment to cloud</li>
    </ul>

    <hr>

    <h2>👨‍💻 Developed By</h2>

    <p>
        Final Year Engineering Project
    </p>

</body>
</html>
