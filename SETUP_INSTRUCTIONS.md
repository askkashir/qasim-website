# Quick Setup Instructions

## The Issue
The chatbot is showing "Our AI assistant is not configured yet" because the Gemini API key is not set up.

## Quick Fix (Option 1 - Use Fallback System)
The chatbot now has an intelligent fallback system that works without the API key! It will:
- Answer questions about the restaurant
- Remember conversation context
- Provide natural responses
- Work immediately without any setup

## Full Setup (Option 2 - Use Gemini API)

### Step 1: Get API Key
1. Go to https://makersuite.google.com/app/apikey
2. Sign in with Google account
3. Click "Create API Key"
4. Copy the key

### Step 2: Add to Environment
Create a `.env` file in your project root:
```
VITE_GEMINI_API_KEY=your_actual_api_key_here
```

### Step 3: Restart Server
```bash
npm run dev
```

## Testing the Chatbot
Try these questions:
- "What's your most popular dish?"
- "What are your hours?"
- "Tell me about the biryani"
- "What drinks do you have?"

The chatbot should now work with intelligent responses and conversation memory!
