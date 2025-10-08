# Gemini API Setup Instructions

## Overview
The chatbot is now configured to use Google's Gemini API for intelligent responses about Spice Garden Bistro.

## Setup Steps

### 1. Get Your Gemini API Key
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated API key

### 2. Configure Environment Variables
Create a `.env` file in your project root with:
```
VITE_GEMINI_API_KEY=your_actual_api_key_here
```

### 3. Restart Development Server
After adding the API key, restart your development server:
```bash
npm run dev
```

## Features

### Intelligent Responses
- Uses Gemini Pro model for natural language understanding
- Context-aware responses based on restaurant information
- Handles various question types about menu, hours, location, etc.

### Fallback System
- If API key is missing: Shows configuration message
- If API fails: Shows technical difficulty message
- Graceful error handling for network issues

### Restaurant Context
The AI is trained with specific information about:
- Restaurant name and cuisine type
- Operating hours and location
- Popular dishes and drinks
- Reservation and payment policies
- Special restaurant policies

## Testing
1. Open the chatbot by clicking the chat button
2. Try asking questions like:
   - "What are your popular dishes?"
   - "What are your hours?"
   - "How can I make a reservation?"
   - "What drinks do you serve?"

## Troubleshooting

### API Key Issues
- Ensure the API key is correctly set in `.env`
- Check that the key has proper permissions
- Verify the key is not expired

### Network Issues
- Check internet connection
- Verify Gemini API is accessible
- Check browser console for error messages

### Response Issues
- The AI will only respond based on provided restaurant information
- For questions outside the scope, it will politely decline
- Responses are designed to be concise and professional

## Security Notes
- Never commit your `.env` file to version control
- Keep your API key secure and don't share it publicly
- Consider using environment-specific keys for production

