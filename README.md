# Multi-Agent AI Tutor for Data Science and Machine Learning

Multi-Agent AI Tutor is an **AI-powered educational assistant** built
using **CrewAI** that provides step-by-step guidance for **Data Science,
Machine Learning, and AI concepts**. Instead of giving direct answers,
the system routes queries to specialized AI agents that break down
complex topics into structured explanations, helping learners build
deeper conceptual understanding.

## 🚀 Features

-   🔹 **Multi-Agent AI System** with specialized agents for different
    learning tasks\
-   🔹 **Step-by-step explanations** for DS/ML/AI concepts\
-   🔹 **Query classification pipeline** that routes questions to the
    most relevant agent\
-   🔹 **Conversational memory support** for follow-up questions and
    multi-turn interactions\
-   🔹 **Interactive Streamlit interface** for easy user interaction

## 🛠️ Tech Stack

-   **AI Framework:** CrewAI\
-   **LLM Orchestration:** LangChain\
-   **LLM Provider:** Groq API (via LiteLLM)\
-   **Backend:** Python\
-   **Frontend:** Streamlit\
-   **Data Validation:** Pydantic

## 📦 Installation

### 1️⃣ Clone the repository

``` bash
git clone https://github.com/Shadab-4123/Multi-Agent-AI-Tutor-for-Data-Science-and-Machine-Learning.git
cd Multi-Agent-AI-Tutor-for-Data-Science-and-Machine-Learning
```

### 2️⃣ Install dependencies

``` bash
pip install -r requirements.txt
```

### 3️⃣ Run the application

``` bash
streamlit run app.py
```

## 🤖 How It Works

1.  The system **classifies the user query** using an LLM-based
    categorization pipeline.
2.  Queries are routed to **specialized agents** designed for tasks such
    as:
    -   Concept explanations
    -   Definitions
    -   Problem solving
    -   Comparisons
    -   Process guidance
    -   Python coding/debugging
3.  The agents generate **structured responses with step-by-step
    explanations**.

## 🤝 Contributing

Contributions are welcome!

1.  Fork the repository\
2.  Create a new branch (`feature-branch`)\
3.  Commit your changes\
4.  Push to your branch and open a Pull Request

## 📜 License

This project is licensed under the **MIT License**.

## 📧 Contact

For questions or suggestions:

-   **GitHub Issues:** Open an issue for bugs or feature requests\
-   **GitHub:** https://github.com/Shadab-4123
