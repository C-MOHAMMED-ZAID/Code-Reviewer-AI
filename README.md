
# 🚀 Code Reviewer – AI-Powered Feedback Tool

An AI-powered code reviewing tool built with React and Gemini 2.0 Flash.  

Writing code is only half the job—*reviewing it makes you better*.  
This project aims to bring intelligent, constructive feedback to every developer, especially those working solo.

**Code Reviewer** is a full-stack **MERN** application that allows developers to input their code and get real-time, AI-generated feedback. It mimics the role of an experienced code reviewer, offering suggestions on code quality, structure, performance, readability, and best practices.

---

## 🎯 Project Purpose

As developers, we often lack access to senior engineers for regular code reviews. This tool helps bridge that gap by using **Google Gemini 2.0 Flash** to provide automated and context-aware suggestions that feel human, practical, and educational.

---

## 🚀 Live Link (Frontend Only)

> **https://code-reviewer-ai-two.vercel.app/**  
**Note:** This link is only for visualizing and interacting with the UI. The backend functionalities like fetching code reviews will not work here.

---

## 🧠 Core Features

### ✨ Simple, Focused UI
- A clean homepage with a **"Get Started"** button to enter the review interface.
- Built with **React** and styled using **Tailwind CSS**, the UI is responsive and distraction-free.

### 💻 Code Submission Interface
- The main app window has a **split layout**:
  - Left Panel: **Code Editor** for JavaScript or Python code.
  - Right Panel: **AI Feedback Section** displaying Gemini-generated reviews.

### 🤖 AI Review Engine
- The backend uses **Google Gemini API (Model: `gemini-2.0-flash`)** via API integration.
- AI behaves like a **Senior Code Reviewer with 7+ years of experience**, following this structured instruction set:

**AI Role Includes:**
- Code Quality Checks
- Error and Bug Detection
- Performance Optimization
- Scalability Advice
- Code Readability and Maintainability
- Industry Best Practices
- Suggestions for Clean Architecture (DRY/SOLID)
- Consistency and Formatting
- Security Awareness

Example Output:
```diff
❌ Issue: fetch() used without await or error handling  
✅ Fix: Add async/await and proper try/catch block  
💡 Tip: Always validate API response before using it
```

## 🏗️ Tech Stack

## Layer	Technology
- Frontend	React.js, Tailwind CSS, Axios
- Backend	Node.js, Express.js
- AI Engine	Google Gemini API (gemini-2.0-flash)
- Dev Tools	VS Code, GitHub, Nodemon

---

## 📂 Project Structure

```
code-reviewer/
│
├── frontend/               # React Frontend
│   ├── src/
│   │   ├── components/   # Reusable UI Components
│   │   ├── pages/        # Main Application Pages
│   │   ├── App.js        # Routing and Layout
│   │   └── index.js      # Entry Point
│   └── package.json
│
├── backend/               # Node.js Backend
│   ├── routes/           # API Endpoints
│   ├── controllers/      # Request Handling Logic
│   ├── services/         # Gemini Integration
│   ├── config/           # API Keys & Environment Setup
│   ├── index.js          # Express Server Entry
│   └── package.json
│
├── README.md
└── .env                  # Environment Variables```

---

## ✍️ How to Use

1. Paste or type your code into the editor.
2. Select the language or context (optional).
3. Click **"Review Code"**.
4. Get instant feedback and suggestions from the AI.

---

## ⚙️ How to Run the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/code-reviewer-ai.git
cd code-reviewer-ai
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file in the `server` directory:

```
GEMINI_API_KEY=your_google_gemini_api_key_here
```

#### 🔑 How to Get Gemini API Key:

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey).
2. Sign in with your Google account.
3. Generate a new API key.
4. Paste it into your `.env` file like shown above.

### 3. Setup Frontend

```bash
cd ../frontend
npm install
```

### 4. Run the Project

In one terminal (for backend):

```bash
cd backend
node server.js
```

> Backend will run on: `http://localhost:3000`

In another terminal (for frontend):

```bash
cd frontend
npm run dev
```

> Frontend will run on: `http://localhost:5173`


##📪 API Endpoints
- Method	Route	Description
- POST	/api/code/review	Submit code for feedback

---

## 🧠 Concepts Practiced

- React fundamentals (components, props, state, events)
- Vite setup
- Axios for API calls
- Node.js + Express.js API
- Integration with Google Gemini 2.0 Flash
- Environment variable management
- Deployment with Vercel (frontend only)

---

## 📈 Future Roadmap

- Support for Java, C++, and other languages
- Downloadable feedback (PDF or text)
- Code highlighting and in-line issue marking
- Admin dashboard with analytics
- Dark mode
- Feedback delivery via email
- Plagiarism and code similarity check

---

## 🙋‍♂️ Why I Built This

- I wanted to create something genuinely useful—not just a practice project, but a tool that could help others too. Building this helped me deepen my understanding of:
- How to integrate third-party AI APIs (Google Gemini)
- Structuring frontend-backend communication
- Designing clean React interfaces with Tailwind CSS
- Handling user input and real-time API interactions

---

## 🧑‍💼 Author

- Mohammed Zaid C
- Full-Stack Developer | MERN | Python | SQL
- 📩 LinkedIn
- 💻 GitHub


## 📧 Contact

If you face any issues or have suggestions, feel free to reach out via [mohammedzaid.connect@gmail.com](mailto:mohammedzaid.connect@gmail.com).


## 📄 License

This project is licensed under the MIT License.
Feel free to fork, modify, contribute, and make it better.

---

## 🙏 Acknowledgements

- Google Gemini API for enabling intelligent code review
- Developer communities and technical blogs
- Fellow developers whose ideas inspired this project
- ChatGPT for brainstorming and architectural feedback
