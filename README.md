# Smart Research and Task Agent (LangGraph)

A LangGraph-based AI agent for **Career and Data Science** tasks. It can search for recent information, explain concepts using Wikipedia, perform calculations, check dates and times, provide career roadmaps, and save useful summaries to notes after human approval.

## Features

- **Six tools:** Tavily Search, Wikipedia, Calculator, Date and Time, Notes Manager, and Career Roadmap.
- **Smart planner:** Identifies which tools are needed for a user's request and extracts relevant inputs such as the topic, search query, and time zone.
- **Human-in-the-loop approval:** Uses LangGraph's `interrupt` mechanism to pause before saving a note. The user can approve or decline.
- **Conversation memory:** SQLite checkpointer stores conversation state between turns when the same `thread_id` is reused.
- **Streaming support:** Allows graph execution and responses to be streamed.
- **Error handling and retries:** Handles tool errors and retries supported operations.
- **Safe calculations:** Uses Python's `ast` module to evaluate supported arithmetic expressions without using `eval()`.

## Tools

| # | Tool | Purpose |
|---|---|---|
| 1 | Tavily Search | Searches the web for recent news and information, including source links. |
| 2 | Wikipedia | Retrieves background information about concepts and topics. |
| 3 | Calculator | Performs arithmetic expressions using a restricted AST-based parser. |
| 4 | Date and Time | Gets the current date, time, and day for a requested time zone; can calculate days remaining in the month. |
| 5 | Notes Manager | Saves, lists, searches, and deletes notes in `notes.json`. |
| 6 | Career Roadmap | Provides learning steps and estimated timelines for Data Science, Machine Learning, Artificial Intelligence, and Data Analyst career paths. |

## LangGraph Workflow

```text
START
  |
  v
Planner
  |
  +--> Research (Tavily)
  +--> Wikipedia
  +--> Calculator
  +--> Date and Time
  +--> Career Roadmap
  |
  v
Summarize
  |
  v
Approval (only when a note needs to be saved)
  |
  v
Save note / Decline
  |
  v
Final response
  |
  v
END
```

The planner selects the tools relevant to the request. The agent does not need to run every tool for every query. The approval step is used when the request involves saving a note.

## Project Files

```text
.
├── Smart_Research_and_Task_Agent.ipynb  # Main notebook and agent implementation
├── requirements.txt                    # Python dependencies
├── README.md                            # Project documentation
├── agent_memory.sqlite                  # Created at runtime; conversation state
└── notes.json                           # Created at runtime; saved notes
```

`agent_memory.sqlite` and `notes.json` are runtime files. They should generally be excluded from Git using `.gitignore`, especially if they contain personal information.

## Requirements

- Python 3.10 or later (use the version supported by the packages in `requirements.txt`)
- A Tavily API key
- Jupyter Notebook or Google Colab
- Internet access for Tavily and Wikipedia requests

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the URL with your GitHub repository URL.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the Tavily API key

Create a free API key at [Tavily](https://tavily.com/).

**Windows PowerShell:**

```powershell
$env:TAVILY_API_KEY="your-key-here"
```

**macOS / Linux:**

```bash
export TAVILY_API_KEY="your-key-here"
```

If the notebook supports a hidden input prompt, you can enter the key when prompted instead. Never upload your API key or commit it to GitHub.

### 4. Run the notebook

Open `Smart_Research_and_Task_Agent.ipynb` in Jupyter Notebook or Google Colab and run the cells in order. If your notebook has a different filename, use that filename.

## Usage

The following example asks the agent to search for current Data Science news, explain Machine Learning, calculate the remaining days in the month, and save a summary.

```python
config = run_agent(
    "Search for the latest news in Data Science, explain Machine Learning using Wikipedia, "
    "calculate how many days are left until the end of this month, and save a summary to my notes.",
    "demo_thread",
)
```

When a note is requested, the graph pauses and displays a preview. Review it before deciding:

```python
decide(config, True)   # Approve: save the note
decide(config, False)  # Decline: do not save the note
```

The exact function arguments may depend on the implementation in the notebook.

### Other example requests

```text
Tell me the current date and time in London.
Calculate (30 * 5) + 20.
Give me a Data Science career roadmap.
Explain supervised and unsupervised learning.
What was my previous request?
```

For conversation history, reuse the same `thread_id` across requests. A different thread ID starts a separate conversation.

## Human Approval for Notes

The agent does not save a requested summary until the user approves it.

- **Approve (`True`):** Saves the note to `notes.json` and reports the note status.
- **Decline (`False`):** Does not save the note and reports that approval was declined.

Example approval prompt:

```text
PAUSED - approval needed

Do you approve saving this summary to your notes?

--- note preview ---
[The summary prepared by the agent appears here.]
```

## Example Output

For a request combining news search, a Wikipedia explanation, a date calculation, and note saving, the agent prepares a summary and pauses for approval.

A successful approval results in a message similar to:

```text
Notes: Note saved successfully!

Sources:
- Article title: https://example.com/article
```

If approval is declined, the agent reports:

```text
Notes: Note NOT saved (approval declined).
```

Search results and dates are live and will vary depending on when the notebook is run.

## Privacy and Security

- Keep `TAVILY_API_KEY` private. Do not hard-code it in a notebook that will be uploaded publicly.
- Do not commit personal notes or conversation databases if they contain private information.
- Review the note preview before approving a save.
- The calculator is restricted to supported arithmetic operations and does not use `eval()`.

## Future Improvements

- Add more career and learning resources.
- Improve source ranking and summarization.
- Add more note organization and export options.
- Build a simple web interface for the agent.

## Author

**Aqsa Manzoor**  
BS Data Science

---

*This project was developed as a Career / Data Science domain AI-agent project using LangGraph and tool integration.*
