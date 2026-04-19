# babySiri-

## Setup

Install dependencies:

```powershell
pip install -r requirements.txt
```

Create a local `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Then add your Groq API key to `.env`:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

You can also set it just for the current PowerShell session:

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

Model:

`llama-3.3-70b-versatile`
