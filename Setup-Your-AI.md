# Setup Your AI 🧠

Your AI tutor needs a "battery" to work. 

This battery is called an **API key** - think of it like a membership card that grants access to smart AI features.

---

## Why Do I Need a Key? 🤔

Plexi doesn't have its own AI. Instead, it connects to external AI providers (like Google, OpenAI, etc.) using YOUR key.

**Benefits:**
- You control which AI model powers your study buddy
- Some providers offer FREE access
- Your data stays between you and the AI provider

---

## Supported AI Providers 🤖

| Provider | Free? | How to Get Key |
|----------|------|--------------|
| **Gemini (Google)** | ✅ Yes (with limits) | aistudio.google.com/app/apikey |
| **OpenRouter** | ✅ Many free models | openrouter.ai/keys |
| **Groq** | ⚡ Fast, has free tier | console.groq.com/keys |
| **Mistral** | ❌ Paid | console.mistral.ai/api-keys |
| **Anthropic (Claude)** | ❌ Paid | console.anthropic.com/settings/keys |
| **OpenAI (GPT)** | ❌ Paid | platform.openai.com/api-keys |

**Our Recommendation:** Start with **Gemini** or **OpenRouter** - both have free options!

---

## Step-by-Step: Get Your Free Gemini Key 🗝️

### Step 1: Go to Google AI Studio
Visit: https://aistudio.google.com/app/apikey

### Step 2: Sign In
If prompted, sign in with your Google account.

### Step 3: Create API Key
- Look for "Get API Key" button
- Click it
- Copy the key (it looks like a long string of letters and numbers)

**🎉 Save this key somewhere safe!**

![Screenshot: Google AI Studio API Key page](../images/gemini-api-key-page.png)

---

## Step-by-Step: Add Key to Plexi 🔧

### Step 1: Open Plexi
Go to: https://plexi.cosmeta.tech

### Step 2: Find Settings
Look for the Settings icon (⚙️) - it's usually in the top right corner.

![Screenshot: Plexi Settings icon location](../images/plexi-settings-icon.png)

### Step 3: Select Your Provider
Choose "Gemini (Google)" from the dropdown.

![Screenshot: Provider dropdown selection](../images/provider-dropdown.png)

### Step 4: Paste Your Key
Paste your API key into the API Key field.

![Screenshot: API Key input field](../images/api-key-input.png)

### Step 5: Choose a Model
Select a model. For free usage, use:
- `gemini-2.5-flash` (recommended, fast + smart)
- `gemini-2.0-flash` (simplest free option)

![Screenshot: Model selection dropdown](../images/model-selection.png)

### Step 6: Save
Click Save. You're all set! 🎉

---

## Important Tips ⚠️

🔒 **Keep it private** - Never share your key publicly

💰 **Free limits** - Gemini gives you plenty free, but if you run out, you can switch to OpenRouter which has many free models

📱 **Key stays on YOUR device** - Plexi stores your key in your browser (localStorage), never on our servers

❓ **Problems?** Check the [Help & Ideas](Help-and-Ideas) page

---

## Troubleshooting 🤔

**"Invalid API key" error?**
- Double-check you copied the full key
- Make sure no extra spaces at the end

**"Quota exceeded" error?**
- You've hit the free limit
- Switch to a different provider or wait until tomorrow

**Need help?** Open an issue on the [Help & Ideas](Help-and-Ideas) page