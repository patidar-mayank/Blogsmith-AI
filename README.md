# Blog Writing Agent

A Streamlit app that uses LangGraph and Groq to plan and write technical blog posts. It can optionally research current topics with Tavily and generate diagrams with Gemini.

## Features

- Routes topics into closed-book, hybrid, or open-book workflows.
- Creates a structured outline and writes its sections as Markdown.
- Optionally gathers research evidence and generates up to three images.
- Shows the plan, evidence, Markdown preview, images, and run logs.
- Saves generated Markdown in the project directory and image files in `images/`.
- Lets you browse previously saved Markdown blogs and download a post or a Markdown-and-images bundle.

## Requirements

- Python 3.10 or newer
- A Groq API key

## Setup

Clone the repository, then create and activate a virtual environment:

```bash
git clone https://github.com/patidar-mayank/Blogsmith-AI.git
cd Blogsmith-AI
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project directory:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

The `.env` file is ignored by Git. Do not commit API keys.

### Optional integrations

To enable web research, install the community integration and add a Tavily key:

```bash
pip install langchain-community
```

```dotenv
TAVILY_API_KEY=your_tavily_api_key
```

To enable image generation, install the Google Gen AI package and add a Google API key:

```bash
pip install google-genai
```

```dotenv
GOOGLE_API_KEY=your_google_api_key
```

Without Tavily, the app can still generate posts but may have no research evidence. Image generation is also optional.

## Run

From the project directory, with the virtual environment activated:

```bash
streamlit run bwa_frontend.py
```

Open the local URL printed by Streamlit, enter a topic, choose an as-of date, and select **Generate Blog**.

## Generated files

Generated posts are saved as Markdown files in the current working directory. Image files are saved under `images/`. The **Past blogs** section lists Markdown files from that directory.

## Troubleshooting

- **Groq authentication or model error:** Check `GROQ_API_KEY` and confirm the configured Groq model is available to your account.
- **No research evidence:** Check that `langchain-community` is installed and `TAVILY_API_KEY` is valid.
- **Image generation unavailable:** Check that `google-genai` is installed and `GOOGLE_API_KEY` is valid. Posts can still be generated without images.
