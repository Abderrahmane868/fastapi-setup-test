# FastAPI Setup Test

A simple app to test the FastAPI setup.

## Getting started

1. Clone the repo on your PC.
2. Go into the project folder:

   ```bash
   cd fastapi-setup-test
   ```

3. Install dependencies:

   ```bash
   uv sync
   ```

4. Start the dev server:

   ```bash
   uv run fastapi dev main.py
   ```

5. Open your browser at http://127.0.0.1:8000/health

You should see:

```json
{"success": "app running successfully"}
```
