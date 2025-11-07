# 💼 Telegram AI Career Assistant 🤖

**An intelligent Telegram bot for job search, resume analysis, and personalized career insights.**  
Built to make the job search process easier — because *finding a job is a job itself*.

---

## 🎯 Project Goal

To provide every job seeker — especially beginners — with a **personal AI career assistant directly on Telegram**, capable of:

- 📄 Analyzing resumes (PDF) using **Gemini AI**
- 💬 Providing personalized feedback and career insights
- 💼 Finding relevant job offers from live, real-world sources
- 🧠 Storing user data in the cloud and replying in their preferred language

---

## ⚙️ What the Bot Does

- Accepts a resume file and extracts structured information
- Uses AI to analyze strengths, weaknesses, and job fit
- Searches for relevant jobs using both Google Custom Search and Telegram group scraping
- Stores user data securely in **Firebase Firestore**
- Responds to career-related questions in a natural, friendly, multilingual tone
- Adapts job search logic based on seniority (Student, Junior, Mid, etc.)

---

## 🧩 Core Technologies

| Component | Role |
|-----------|------|
| **Python** | Main development language |
| **Telebot / Telethon** | Telegram interaction & group scraping |
| **Gemini API** | AI-based text understanding & resume analysis |
| **Firebase Firestore** | Cloud-based storage of user profiles |
| **Google Custom Search API** | External job search from real websites |
| **pypdf** | Extracting text from PDF resumes |
| **dotenv** | Secure configuration with environment variables |

---

## 🚀 Features

- 🤖 Resume analysis powered by **Google Gemini**
- 📄 Smart parsing of multi-page PDF resumes
- 🔍 Real-time job search from Google and Telegram groups
- 💬 Natural conversation with multilingual intent detection
- 📊 Job matching logic based on user skills and experience
- 🧠 Personalized evaluation reports with tips and insights
- 🔐 Secure storage and profile customization with Firestore
- ⚙️ Modular command structure for future extensibility

---

## 🎓 Learning Journey

This project began as a personal challenge to build something real with AI — not just a demo, but a tool that could actually help people.

During development, I learned how to:

- Combine AI, databases, messaging platforms, and APIs into one full-stack system
- Use **prompt engineering** effectively to get accurate responses from large language models
- Manage user state and multilingual replies in a conversational bot
- Parse PDFs reliably and extract clean, structured resume data
- Design fallback logic for incomplete AI responses (e.g., cleaning malformed JSON)
- Securely handle secrets and environment variables
- Structure a project with clarity and separation of concerns

---

## 🧠 ChatGPT as My Mentor

Throughout the process, I relied heavily on **ChatGPT** as a learning mentor — not just a coding assistant.

It helped me:
- Define clear **milestones** and break the project into manageable steps
- Understand what really matters when building a job-search tool
- Choose the right technologies and architecture
- Debug complex logic and improve my understanding of key libraries

I didn’t use it to write the full code for me — I used it to **think better, learn deeper, and build independently**.  
The experience was like having a senior developer by my side, guiding me toward better decisions.

---

## 🎬 Project Demo

The bot performs a full user journey:

1. Resume (PDF) upload and parsing 📄  
2. Resume analysis via Gemini 🤖  
3. Job search from Google and Telegram 💼  
4. Personalized feedback, insights, and job recommendations ✨

*→ Demo video to be added soon.*

---

## 📚 Key Resources & References

Here are some of the resources that helped me build and understand the core functionality:

- [Tutorial : Google Search Console API🚀using Python🐍 with Google Colab](https://youtu.be/ptWJkrd0vqc)  
- [Search The Web With Google Custom Search API In Python](https://youtu.be/4YhxXRPKI0c)  
- [Python Telegram Bot with Custom Keyboard, Buttons, and Images](https://youtu.be/5qzsKXxElQ4)  
- [Telegram Bot Python #2 - Reply Keyboard, Inline Keyboard, Callbacks (aiogram)](https://youtu.be/HXVi2zT7l_c)  
- [#07 Telegram Bot Python Tutorial| Reply Keyboards & Button Handling](https://youtu.be/qJM0garXQ6E)  
- [Firebase + python: adding documents to firebase firestore](https://youtu.be/iVsjrkCRsQU)  
- [Gemini + Telegram || Let's create a telegram bot with Gemini AI](https://youtu.be/IDhLOJH8Qlk)  
- [Gemini API with Python - Getting Started Tutorial](https://youtu.be/qfWpPEgea2A)  
- [How to Create Telegram Bot (2024) | Register Telegram Bot](https://youtu.be/7a8UWhJWurs)  

*Feel free to expand this section with additional sources or documentation.*

> **Note:** In addition to the tutorials above, I also used **ChatGPT** and **Stack Overflow** extensively to understand unfamiliar concepts, troubleshoot errors, and explore best practices.

---

## 🧾 Why I Built This

I wanted to explore how AI can actively support job seekers — especially students and juniors — not just by answering questions, but by **offering real help in real time**.

Instead of hardcoded sample jobs, the bot fetches real listings using live queries from:

- Google (via the Custom Search API)
- Job-related Telegram groups

This ensures that every user gets real opportunities — not fake demos.

The final result is a working MVP that connects intelligent resume understanding with relevant, real-world job searches — all inside a messaging app people already use.

---

## 🤝 Let’s Connect

While the source code is currently private, I'm open to:

- Feedback from recruiters, developers, and job seekers
- Collaborations or product conversations
- Exploring next steps for launching this as a standalone product

Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/noam-cohen-9713832a5/) or by [email](https://mail.google.com/mail/?view=cm&fs=1&to=noamfvi423@gmail.com) — I'd love to hear from you.

---

## 🧾 Summary

This bot combines AI, automation, and conversational UX to simplify the hardest part of starting a career: getting going.

It demonstrates full-stack capabilities in:

- API integration & AI-driven reasoning
- Secure cloud data management
- Natural language understanding and multilingual support
- Designing human-centered, accessible tools with real-world value

It’s not just a code project — it’s a real solution with potential to grow.
