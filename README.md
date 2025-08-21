# 📚 AI-Powered Study Guide Generator

## Overview
This project is a web application that generates a customized study guide on any topic using an AI model. Designed for students, it provides a simple and efficient way to create structured study materials, including key concepts, straightforward explanations, and practice questions. The application demonstrates the practical integration of an AI API to build a valuable educational tool.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js & Express.js
- **AI API:** Gemini API or OpenAI API

## Setup and Installation

### Prerequisites
- Node.js installed
- API key for Gemini or OpenAI

### Installation Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ai-powered-study-generator.git
   cd ai-powered-study-generator
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Configure your API key:**
   ```env
   API_KEY="your_api_key_here"
   ```

### Running the Application
```bash
node server.js
```
The app will be available at `http://localhost:3000`.

## Features
- **On-Demand Generation**: Instantly creates a study guide.
- **Structured Output**: Key concepts, explanations, and quizzes.
- **User-Friendly Interface**: Clean and simple design.

## Technical Workflow
```mermaid
sequenceDiagram
    autonumber
    participant UI as Frontend UI
    participant API as Express API
    participant LLM as AI Model (OpenAI/Gemini)

    UI->>API: POST /generate {topic}
    API->>LLM: Send prompt with constraints
    LLM-->>API: Returns JSON (summary, key points, quiz)
    API-->>UI: Send structured response
    UI->>User: Display study guide
```
