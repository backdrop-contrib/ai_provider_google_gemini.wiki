## AI Provider Google Gemini

Use Google Gemini in Backdrop to draft text, analyze images, generate images, or create embeddings for semantic search. Pick a model that supports the operation your feature needs.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create a Gemini API key in Google AI Studio and store it as an Authentication key in Backdrop. [Google AI Studio API keys](https://aistudio.google.com/app/apikeys) Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select **Google Gemini API Key** in the Google Gemini settings and save.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Try a short chat prompt first. For image analysis, select a vision-capable Gemini model and supply an image through the calling feature. For image generation, choose a Gemini model that returns image data through the native `generateContent` API. For semantic search, use an embedding model.

The adapter supports Gemini-native chat, tool calling, structured JSON when supported by the model, and single or batch embeddings. Batch embeddings return floating-point vectors. Streaming chat and the separate speech and moderation operations are unavailable.

If model discovery fails, check the key, Google project access, and quotas. If an operation rejects a model or returns no image, check its supported operations and review its assignment in **Model Capabilities** at `admin/config/ai/settings/capabilities/google_gemini`. [Gemini model documentation](https://ai.google.dev/models)
