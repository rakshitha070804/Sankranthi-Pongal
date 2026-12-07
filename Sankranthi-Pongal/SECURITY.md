# Security notes

- Never commit `.env` or paste a real API key into source files, logs, screenshots, or chat.
- If an API key was previously committed or shared, revoke it and create a replacement before running this project.
- Store the replacement only in a local `.env` file. The `.env` file is excluded by `.gitignore` and is not included in this ZIP.
- Do not commit `Gemini_Raw_Response.txt` without reviewing it first.
- The application does not print the API key or its length.
