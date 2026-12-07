# Meeting Notes to Action Items Agent

An AI agent that turns meeting transcripts into structured decisions, owner-assigned action items, and Google Calendar links, built with Google Gemini, Pydantic and Gradio.

## Features

- Extracts decisions and action items as validated JSON
- Keeps only tasks with a clear owner and deadline, and ignores casual remarks
- Converts relative deadlines ("Friday", "tomorrow") into exact dates (PKT, UTC+5)
- Generates a pre-filled Google Calendar link for every action item
- Shows a live calendar that highlights today and upcoming deadlines
- Falls back to another Gemini model automatically if one is unavailable
- Accepts a `.txt` upload, pasted text, or built-in sample transcripts

## Tech Stack

Python, Google Gemini (`google-genai`), Pydantic, Gradio, Google Colab

## Getting Started

1. Open `meeting_notes_to_action_item_agent.ipynb` in Google Colab.
2. Install dependencies:
   ```bash
   pip install google-genai pydantic gradio
   ```
3. Get an API key from [Google AI Studio](https://aistudio.google.com/) and save it in Colab Secrets as `GEMINI_API_KEY` (enable Notebook access).
4. Run all cells. The final cell launches the Gradio app.

## Usage

Upload or paste a transcript, then click **Extract Action Items & Highlight Calendar** to see the decisions, action items table, calendar links and JSON output.

## Limitations

- Built for Google Colab (uses Colab Secrets)
- The calendar widget highlights deadlines in the current month only

## Author

**Misbah Imran**
GitHub: (https://github.com/misbahimrandhoria2010-cyber)
