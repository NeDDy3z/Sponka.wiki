## Handwriting to text

1. Open Preferences > OCR and pick the handwriting recognition language. Download its model there (you can delete it later).
2. In a note, select your handwriting with the select tool.
3. Tap **Convert to text** in the selection menu.

The handwriting becomes an editable text box.

## Handwriting to math

Turn a handwritten formula into editable LaTeX.

1. Open Preferences > OCR and pick a math model. Each one shows its download size, the RAM it needs and how fast it is. Download it once, then it works offline.
2. Select the formula and tap **Convert to math**.

> The following is new and still a work in progress. It comes with the next release.

- **Background conversion**: the conversion runs in the background, and suggestions show up under the formula. Tap one to use it.
- **Training**: teach the model your handwriting. Tap **Train** next to the model, write each formula on the pad the way you normally do and tap **Next**. Write at least the minimum shown, more is better. Every training adds up, and you can train again any time. Past trainings are listed there and can be deleted.
- **Learning from fixes**: when you fix a converted formula, the model learns from it.
- **New model**: when you download another model, Sponka offers to train it from the formulas you already wrote, so you don't have to write them again.
- Training syncs with [[Cloud sync]] and is part of the settings backup.

### Custom LLM API

Instead of an on-device model, you can send the handwriting to an AI model you pick, either a public one with an API key or one you host yourself. It must read images and use the OpenAI chat completions format, which most providers and self-hosted servers support.

1. In Preferences > OCR, choose **Custom LLM API**.
2. Fill in the **API URL**, for example:
   - OpenAI: `https://api.openai.com/v1`
   - Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`
   - Claude: `https://api.anthropic.com/v1`
   - OpenRouter: `https://openrouter.ai/api/v1`
   - Ollama: `http://<computer>:11434/v1`
3. Add the **API key** (most self-hosted models don't need one) and the **Model** name.
4. Tap **Test**. It sends a sample formula and shows what came back.

Your handwriting is sent to that server when you convert. The API key stays on the device. Use https for anything outside your home network.

## Typed text to equation

In a typed text box, write plain maths like `int_0^1 x^2 dx`, select it and tap the **Equation** button in the text toolbar. It turns into a formula.

## Maths keyboard

Sponka has a keyboard just for equations. Open **Maths keys** from the menu while editing an equation or in the formula editor.
