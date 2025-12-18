# AI Agent - Python Project

A robust AI agent built with Python, leveraging `langgraph` and `langchain` to perform calculations and engage in conversational interactions. This project demonstrates how to build a ReAct agent capable of using tools to solve problems.

## 🚀 Features

-   **Interactive Chat**: Engage in natural language conversations.
-   **Tool Integration**: Includes a calculator tool for precise arithmetic operations.
-   **Extensible Design**: Built using the LangChain and LangGraph frameworks, allowing for easy expansion with new tools and capabilities.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

-   **Python 3.13** or higher
-   **UV** (An extremely fast Python package and project manager) - *Optional but recommended*

## 🛠️ Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd ai-agent
    ```

2.  **Set up the environment:**
    Install dependencies using your preferred package manager (e.g., `uv`, `pip`).

    Using `uv`:
    ```bash
    uv sync
    ```

    Using `pip`:
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: If a `requirements.txt` is not present, ensure you install `langchain`, `langchain-groq`, `langgraph`, and `python-dotenv`)*

## 🔑 Configuration (.env Setup)

To use the AI Agent, you need to configure your environment variables.

1.  **Get your Groq API Key:**
    -   Visit the [Groq Console](https://console.groq.com/keys).
    -   Create a new API key and copy it.

2.  **Create the `.env` file:**
    -   In the root directory of the project (same level as `main.py`), create a new file named `.env`.

3.  **Add your API Key:**
    -   Open the `.env` file and paste your key in the following format:

    ```env
    GROQ_API_KEY=<your_groq_api_key_here>
    ```

    *Replace `<your_groq_api_key_here>` with the actual key you copied.*

    > [!IMPORTANT]
    > Never share your `.env` file or commit it to version control. It is already verified to be in your `.gitignore`.

## 🏃‍♂️ Usage

Run the main script to start the agent:

```bash
python main.py
```
*Or if using a virtual environment managed by uv:*
```bash
uv run main.py
```

**Example Interaction:**
```
Welcome! I'm your AI assistant. Type 'quit' to exit.
You can ask me to perform calculations or chat with me.

You: Calculate 5.5 + 4.5
Assistant: The sum of 5.5 and 4.5 is 10.0
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
