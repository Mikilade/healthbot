# healthbot
This repository and codebase satisfies the HealthBot AI Agent Project for Udacity AI Agents course.

## Setting up the virtual environment
To set up the virtual environment for this project, utilize the following steps in order:

- **Create venv**
```bash
python3 -m venv .venv
```
- **Activate (Linux/macOS)**
```bash
source .venv/bin/activate
```
- **Install deps**
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
- **Deactivate**
```bash
deactivate
```

## Environment variable Configuration (config.env)

The project notebook loads environment variables from a `config.env` file at the project root via `load_dotenv('config.env')`.

Create a file `config.env` with your API keys (`OpenAI` and `Tavily`):

```env
# Standard OpenAI usage (if not using Vocareum)
OPENAI_API_KEY=sk-...

# Tavily (required for web search)
TAVILY_API_KEY=tvly-...

# Vocareum (optional; if provided (Udacity course provisioned this for example), the notebook maps these to standard OpenAI env vars)
VOCAREUM_OPENAI_API_KEY=sk-...
# Optional custom base URL for Vocareum/OpenAI endpoint
VOCAREUM_OPENAI_BASE_URL=https://<your-vocareum-endpoint>
```

Notes:
- **If Vocareum variables are set**, the notebook will set `OPENAI_API_KEY` and base URL automatically.
- Ensure `TAVILY_API_KEY` is set; Tavily is required for the trusted-source search step.

## Run the project Jupyter Notebook
To see the project in action, run the `healthbot.ipynb` Jupyter notebook with the following steps:


1. **Activate the virtual environment** (see above) and install dependencies.
2. **Create `config.env`** with the variables shown in the Configuration section.
3. **Start Jupyter** (install if needed: `pip install jupyter`):
   ```bash
   jupyter lab
   # or
   jupyter notebook
   ```
4. Open `healthbot.ipynb` and run all cells top-to-bottom.

During session execution you will be prompted in the notebook output area for input at multiple stages of the conversation (topic selection, comprehension check readiness, quiz answer, etc.).

## The Details: Workflow Nodes (LangGraph)

The workflow is defined in `healthbot.ipynb` using LangGraph nodes and edges:

- **ask_topic**: Prompts for the health topic/condition the user wants to learn about.
- **search_tavily**: Searches reputable medical sources via Tavily (`cdc.gov`, `nih.gov`, `medlineplus.gov`, `mayoclinic.org`, `who.int`, `nhs.uk`, `cancer.gov`, `heart.org`, `diabetes.org`).
- **summarize_sources**: Produces a 4 paragraph patient-friendly Markdown summary and a separate Sources list (also in Markdown).
- **prompt_ready_check**: Asks if the user is ready for a comprehension check.
- **wait_then_reprompt**: If user is not ready, waits 60 seconds and re-prompts (loops until ready).
- **generate_quiz**: Generates one free-response question with key points, displayed in Markdown with a 15-second reading notice.
- **wait_then_prompt_answer**: Waits 15 seconds, then collects the user's free-response answer.
- **grade_quiz**: Grades the user response with a letter grade (A–F) with justification and quotes from the earlier summary.
- **present_feedback**: Displays the grader agent's grade and feedback in Markdown.
- **ask_restart**: Asks the user whether they want to learn a new topic or exit.
- **reset_state**: Clears previous state (session data) for privacy/accuracy (clean slate) and returns to `ask_topic` node if restarting.

## Typical Session Flow (User POV)

- **Input**: Enter your topic (e.g., "hypertension").
- **Summary**: A clear 4 paragraph summary appears with a curated Sources list.
- **Readiness Check**: Ask if you're ready for a quiz. If not ready, the system will snooze 60s and ask again.
- **Quiz**: One free-response question appears and after 15 seconds you’ll be prompted to answer (no time limit).
- **Feedback**: You’ll receive a letter grade with rationale and quotes from the summary that support the reasoning.
- **Restart**: Choose to learn about another topic or exit.
