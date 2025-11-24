# API Keys Configuration

This project supports multiple methods for storing API keys securely.

## Method 1: Environment Variables (Recommended for Development)

Set environment variables in your shell or IDE:

```bash
export OPENAI_API_KEY="sk-your-key-here"
export ELEVEN_LABS_API_KEY="your-key-here"
export ELEVEN_LABS_VOICE_ID="your-voice-id-here"
```

### In Xcode:
1. Edit your scheme (Product → Scheme → Edit Scheme)
2. Select "Run" → "Arguments" tab
3. Add environment variables in the "Environment Variables" section

### Using .env file (local development):
1. Copy `.env.example` to `.env`
2. Fill in your actual API keys
3. Load them in your terminal: `source .env`

## Method 2: Plist File (For iOS App)

1. Keep `API_Keys_gitignored.plist` in your local project (already gitignored)
2. Replace placeholder values with your actual keys
3. The file will not be committed to git

## Method 3: User Interface (Runtime)

Users can enter their OpenAI API key through the app's settings menu, which stores it in UserDefaults.

## Priority Order

The app checks for API keys in this order:
1. **Environment variables** (highest priority)
2. **Plist file** 
3. **UserDefaults** (user-entered via UI)
4. Empty string (if none found)

## Security Notes

- Never commit actual API keys to git
- `.env` and `API_Keys_gitignored.plist` are in `.gitignore`
- Environment variables are recommended for CI/CD and development
- The plist approach works for the iOS app itself
