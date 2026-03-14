# AI Voice Agent

A real-time AI voice agent powered by Google Gemini and VideoSDK (VoiceSDK) that can answer phone calls.

## Prerequisites

- Python 3.10+
- A VideoSDK account
- A Twilio account (for phone numbers)
- A Google AI Studio account (for Gemini API key)

## Setup Instructions

### 1. Create a VideoSDK (VoiceSDK) Account

1. Visit [VideoSDK](https://videosdk.live/) and sign up for an account
2. After registration, go to the Dashboard
3. Navigate to the API Keys section
4. Copy your **Auth Token** - this will be your `VIDEOSDK_AUTH_TOKEN`

### 2. Get a Phone Number (Twilio)

1. Visit [Twilio](https://www.twilio.com/) and sign up for an account
2. After registration, go to the Twilio Console
3. Navigate to **Phone Numbers** → **Buy a Number**
4. Select a phone number with voice capabilities
5. Purchase the number and note your:
   - **Account SID** - Found in Twilio Console dashboard
   - **Auth Token** - Found in Twilio Console dashboard (hidden by default, click to reveal)
   - **Phone Number** - The number you purchased

### 3. Get Google Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click on "Create API Key"
4. Copy the generated API key - this will be your `GOOGLE_API_KEY`

**Note:** Make sure to enable the Gemini API in Google Cloud Console if prompted.

### 3. Configure Environment Variables

1. Rename the `.env.example` file to `.env` (or create a new one)
2. Add your credentials:

```env
# VideoSDK Authentication Token
VIDEOSDK_AUTH_TOKEN=your_videosdk_auth_token_here

# Google Gemini API Key
GOOGLE_API_KEY=your_google_api_key_here

# Twilio Credentials (for phone numbers)
TWILIO_ACCOUNT_SID=your_twilio_account_sid_here
TWILIO_AUTH_TOKEN=your_twilio_auth_token_here
TWILIO_PHONE_NUMBER=your_twilio_phone_number_here
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Agent

```bash
python main.py
```

## Project Structure

- [`main.py`](main.py) - Main application file containing the voice agent implementation
- [`.env`](.env) - Environment variables configuration (contains API keys)
- [`requirements.txt`](requirements.txt) - Python dependencies

## How It Works

1. **Agent Setup**: The [`MyVoiceAgent`](main.py:14) class defines the AI assistant's behavior and personality
2. **Gemini Integration**: Uses Google Gemini 2.5 Flash model with native audio support for real-time voice conversations
3. **Telephony**: VideoSDK handles the phone call connection and audio streaming
4. **Real-time Pipeline**: Audio is streamed bidirectionally between the caller and Gemini AI

## Environment Variables Reference

| Variable | Description |
|----------|-------------|
| `VIDEOSDK_AUTH_TOKEN` | Your VideoSDK authentication token from the dashboard |
| `GOOGLE_API_KEY` | Your Google Gemini API key from Google AI Studio |
| `TWILIO_ACCOUNT_SID` | Your Twilio Account SID from the console |
| `TWILIO_AUTH_TOKEN` | Your Twilio Auth Token from the console |
| `TWILIO_PHONE_NUMBER` | Your purchased Twilio phone number |

## Important Notes

- The agent uses `gemini-2.5-flash-native-audio-preview-12-2025` model for real-time voice
- Voice is set to "Leda" - you can change this in [`GeminiLiveConfig`](main.py:32)
- The agent handles up to 10 concurrent calls (`max_processes=10`)
- Ensure your API keys have sufficient quota for production use

## Troubleshooting

- **Authentication Error**: Verify your `VIDEOSDK_AUTH_TOKEN` is correct
- **Gemini API Error**: Check your `GOOGLE_API_KEY` and ensure the API is enabled
- **Port Already in Use**: Change the `port` in [`Options`](main.py:63) if 8081 is occupied
