# How to Configure the AI (M.I.S.S.)

This module uses AI to generate sarcastic commentary on rolls and answer rule questions. You can configure it to use **Google Gemini** and/or **OpenRouter**. It is recommended to configure both to maximize your available free quota.

### ⚠️ IMPORTANT DISCLAIMERS
*   **Your Responsibility:** You are solely responsible for your API accounts and any settings you configure. While some providers offer free tiers, it is your responsibility to ensure you do not enable paid billing unless you intend to. The creators of this module are not responsible for any charges incurred.
*   **Security:** Never share your API keys with anyone. Treat them like passwords.
*   **GM Exclusive:** API configuration is restricted to the **Game Master**.
*   **Data Privacy:** Game context (actor details, roll results, rules) is sent to the AI provider to generate responses.

---

### Option 1: Google Gemini (Google Direct)

Google's Gemini API is fast and currently offers a generous free tier.

1.  **Get Your API Key**
    1.  Go to [Google AI Studio](https://aistudio.google.com/).
    2.  Sign in with your Google account.
    3.  Click **"Get API key"** (or "Create API key").
    4.  Copy the API Key string.

2.  **Configure in Foundry VTT**
    1.  Open your Foundry VTT world.
    2.  Go to **Game Settings** -> **Configure Settings** -> **Module Settings**.
    3.  Find **Daggerheart: M.I.S.S.** and click the **"AI Providers & Models"** button.
    4.  In the **Gemini** tab, paste your key into the **Gemini API Key** field.
    5.  Click **Save Changes**.

    *Note: The module comes with a default list of models that rotate automatically to maximize your free quota. You don't need to configure anything else.*

---

### Option 2: OpenRouter

OpenRouter provides access to many different AI models (GPT-4, Claude, DeepSeek, etc.) via a single API key.

1.  **Get Your API Key**
    1.  Go to [OpenRouter.ai](https://openrouter.ai/).
    2.  Sign up or log in.
    3.  Go to your **Keys** page and create a new key.
    4.  Copy the API Key string.

2.  **Configure in Foundry VTT**
    1.  Open your Foundry VTT world.
    2.  Go to **Game Settings** -> **Configure Settings** -> **Module Settings**.
    3.  Find **Daggerheart: M.I.S.S.** and click the **"AI Providers & Models"** button.
    4.  Switch to the **OpenRouter** tab.
    5.  Paste your key into the **OpenRouter API Key** field.
    6.  Click **Save Changes**.

    *Note: The module comes with a default list of free models that rotate automatically to maximize your free quota. You don't need to configure anything else.*