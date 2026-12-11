# 🚀 ReadyBuild Resume – AI-Powered Resume Builder

<p align="center">
  <strong>Build Professional. Stand Out. Get Hired.</strong>
</p>

<p align="center">
  An AI-powered resume builder designed to help users create professional, ATS-friendly resumes with intelligent suggestions, resume analysis, and multiple downloadable formats.
</p>

---

## 📌 About The Project

**ReadyBuild Resume** is an AI-powered web application that helps users create, customize, analyze, and improve their resumes.

The platform combines traditional resume-building functionality with AI-powered assistance to make resume creation easier and more effective.

Users can choose from professionally designed templates, enter their personal and professional information, generate resumes, analyze their ATS compatibility, receive AI-generated improvement suggestions, and download their resumes in PDF or Word format.

The application also provides secure user authentication, email OTP verification, password recovery, resume management, and an AI Career Assistant chatbot.

---

## ✨ Key Features

### 📝 1. Professional Resume Builder
- Create professional resumes using a guided form.
- Add personal information, education, skills, projects, and experience.
- Generate customized resumes.
- Edit previously created resumes.
- Preview resumes before downloading.

### 🎨 2. Multiple Resume Templates
- Modern Template
- Classic Template
- Minimal Template
- Visual template previews.
- Choose a template according to your professional requirements.

### 🤖 3. AI-Powered Resume Analysis
- Analyze generated resumes using AI.
- Get an overall ATS compatibility score.
- Evaluate keyword matching, structure, and readability.
- Receive personalized feedback on resume quality.

### 💡 4. AI Suggestions & Download Options
- Get AI-generated suggestions to improve resume content.
- Identify areas that need improvement.
- Receive recommendations for improving project descriptions, skills, and professional presentation.
- Download generated resumes in **PDF format**.
- Download resumes in **Microsoft Word (.docx) format** for further editing.
- Preview the resume before downloading.

### 💬 5. AI Career Assistant
- Interactive AI-powered chatbot.
- Get career-related guidance.
- Ask questions about resume improvement.
- Receive suggestions about technical skills and career preparation.
- Get guidance for job roles and interview preparation.

### 🔐 6. User Authentication
- User registration and login.
- Email OTP verification during registration.
- Secure password handling.
- Forgot password functionality.
- Password reset using email verification.
- Session-based authentication.

### 📂 7. Resume Management
- Save generated resumes.
- View previously created resumes.
- Edit existing resumes.
- Create multiple resumes.
- Manage your resume collection.

### 📱 8. Additional Features
- Responsive user interface.
- Dark-themed modern design.
- Contact section.
- Interactive navigation.
- Customizable resume content.

---

## 🖥️ Application Screenshots

### 🏠 Home Page

The landing page introduces ReadyBuild Resume and highlights its major features.

![Home Page](docs/images/home.png)

### 🔑 Login Page

Secure login interface for registered users.

![Login Page](docs/images/login.png)

### 📝 Registration Page

Create an account and verify your email using OTP authentication.

![Registration Page](docs/images/register.png)

### 🎨 Resume Templates

Choose from three professionally designed resume templates.

![Resume Templates](docs/images/template.png)

### 📄 Resume Builder

Enter personal information, professional details, education, skills, and other resume information.

![Resume Builder](docs/images/resume-builder.png)

### 📊 AI Resume Analysis

Analyze your resume and receive an ATS compatibility score with detailed feedback.

![ATS Analysis](docs/images/ats-analysis.png)

### 💡 AI Suggestions & Download Options

Receive AI-generated improvement suggestions and download your resume in PDF or Word format.

![AI Suggestions and Download Options](docs/images/ai-suggestions-and-download-options.png)

### 👁️ Resume Preview

Preview your generated resume before downloading it.

![Resume Preview](docs/images/resume-preview.png)

### 💬 AI Career Assistant

Interact with the AI-powered chatbot for career guidance and resume-related assistance.

![AI Chatbot](docs/images/chatbot.png)

### 📩 Contact Section

Contact section for user communication and queries.

![Contact Section](docs/images/contact.png)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework and REST APIs |
| MySQL | Database management |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Google Gemini API | AI-powered features |
| Resend API | Email OTP delivery |
| jsPDF | PDF resume generation |
| python-docx | Word document generation |
| Git & GitHub | Version control and collaboration |

---

## 🏗️ Project Architecture

The application follows a modular Flask architecture using separate route modules and utility files.

```text
AI-Resume-Builder/
│
├── backend/
│   │
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── ai_routes.py
│   │   ├── auth_routes.py
│   │   ├── resume_routes.py
│   │   └── test_route.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   └── email_utils.py
│   │
│   ├── app.py
│   ├── config.py
│   ├── database.py
│   ├── requirements.txt
│   └── .env
│
├── Frontend/
│   │
│   ├── assets/
│   │   └── favicon.png
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── index.html
│
├── docs/
│   └── images/
│       ├── home.png
│       ├── login.png
│       ├── register.png
│       ├── template.png
│       ├── resume-builder.png
│       ├── ats-analysis.png
│       ├── ai-suggestions-and-download-options.png
│       ├── resume-preview.png
│       ├── chatbot.png
│       └── contact.png
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run ReadyBuild Resume locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Durgesh9604/AI-Resume-Builder.git
```

### 2. Navigate to the Project

```bash
cd AI-Resume-Builder
```

### 3. Create a Virtual Environment

```bash
cd backend

python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Configure the required environment variables for:

- Flask secret key
- MySQL database credentials
- Google Gemini API key
- Resend API key and email configuration

Use the variable names expected by the application's configuration and database modules.

**Important:** Never upload your `.env` file or expose API keys, database passwords, or other sensitive credentials publicly.

### 7. Configure the Database

- Install and configure MySQL.
- Create the required database.
- Configure the database connection credentials.
- Ensure the required application tables are available.

### 8. Run the Application

From the `backend` directory, execute:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

---

## 🔒 Security & Privacy

- Environment variables are used to manage sensitive configuration.
- Passwords are securely handled by the authentication system.
- Session cookies use HTTP-only and SameSite settings.
- Email verification helps validate user registration.
- Database connections are closed after operations.
- API credentials are not included in the public repository.

---

## 🎯 Project Objectives

The main objectives behind ReadyBuild Resume are:

1. Simplify the resume creation process.
2. Help users create professional and ATS-friendly resumes.
3. Use AI to provide meaningful resume improvement suggestions.
4. Make resume analysis accessible through an easy-to-use interface.
5. Provide downloadable resumes in commonly used formats.
6. Offer career-related assistance through an AI chatbot.

---

## 🚀 Future Enhancements

Some possible improvements for future versions include:

- Job description-based resume optimization.
- Advanced ATS keyword matching.
- More professional resume templates.
- Additional AI-powered career recommendations.
- Enhanced resume analytics.
- More customization options for resume layouts.

---

## 👨‍💻 Contributors

This project was collaboratively developed by:

### Durgesh Singh

**Full Stack Developer | AI Enthusiast**

- GitHub: [Durgesh9604](https://github.com/Durgesh9604)
- LinkedIn: [Durgesh Singh](https://www.linkedin.com/in/durgeshsingh9604/)

### Athrav Singh

**Project Contributor**

- GitHub: [Athravsingh66](https://github.com/Athravsingh66)
- LinkedIn: [Athrav Singh](https://www.linkedin.com/in/athrav-singh/)

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

If you would like to contribute:

1. Fork this repository.
2. Create a new feature branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for more information.

---

<p align="center">git add README.md docs/
git commit -m "Update professional README with screenshots and documentation"
git push origin main
  <strong>ReadyBuild Resume</strong>
  <br>
  Build Professional. Stand Out. Get Hired. 🚀
  <br><br>
  Made with ❤️ by Durgesh Singh and Athrav Singh
</p>