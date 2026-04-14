
Plexi's Chat feature needs an AI provider to answer your questions.

An **API key** is like a private password that lets Plexi use an AI model from your account. You only need to set it up once on a device.

## Do I Need This?

You need an API key only for **Chat**.

You do not need an API key to browse files in **Materials**.

## Recommended Option

Start with **Gemini (Google)** because it is simple to set up and usually has a free tier.

You can also use OpenRouter, Groq, Mistral, Anthropic, or OpenAI if you already have an account with them.

## Supported Providers

| Provider in Plexi | Good for | Key page |
| --- | --- | --- |
| Gemini (Google) | Most students, free starting option | https://aistudio.google.com/app/apikey |
| OpenRouter (Free) | Trying free community models | https://openrouter.ai/keys |
| Groq | Fast responses, free tier availability may vary | https://console.groq.com/keys |
| Mistral | Paid or limited account use | https://console.mistral.ai/api-keys/ |
| Anthropic | Claude models | https://console.anthropic.com/settings/keys |
| OpenAI | GPT models | https://platform.openai.com/api-keys |

Provider limits and prices can change, so check the provider's own website before adding billing details.


## Get a Gemini API Key

1. Open https://aistudio.google.com/app/apikey
2. Sign in with your Google account.
3. Click **Create API key** or **Get API key**.
4. Copy the key.
5. Keep it private. Do not post it in GitHub Issues, WhatsApp groups, screenshots, or public chats.

## Add the Key in Plexi

1. Open Plexi: https://plexi.cosmeta.tech
2. Click the **Settings** icon.
3. Select your provider. For most students, choose **Gemini (Google)**.
4. Select a model.
5. Paste your API key.
6. Keep **Remember on this device** enabled if this is your own laptop or phone.
7. Click **Save Settings**.

For Gemini, start with:

- `gemini-2.5-flash`
- `gemini-2.0-flash`

Use the default model unless you already know which one you want.

## What "Remember on This Device" Means

If enabled, Plexi saves your provider, model, and API key in your browser's local storage.

This means:

- You do not need to paste the key every time.
- The key stays on that browser and device.
- If you clear browser data, use another browser, or switch devices, you may need to add it again.

If you are on a shared college lab computer, turn this option off or clear settings after use.

## Common Errors

| Error | What it usually means | What to try |
| --- | --- | --- |
| Invalid API key | The key is wrong, incomplete, expired, or for a different provider. | Copy the full key again and confirm the selected provider. |
| Rate limit exceeded | Too many requests were sent in a short time. | Wait a minute and try again. |
| Quota exceeded | Your provider's free or paid limit is over. | Wait for reset, switch provider, or check your provider account. |
| Payload too large | The selected model cannot handle the amount of material context. | Ask a more specific question or use a larger-context model. |
| Failed to reach provider | The AI provider may be down or blocked by network settings. | Try again later or switch provider. |

## Safety Rules

- Never share your API key publicly.
- Do not upload screenshots that show your key.
- Do not paste your key into GitHub Issues when asking for help.
- If you accidentally shared a key, delete it from the provider dashboard and create a new one.

Next: [Using the AI Assistant](Using-the-AI-Assistant)
