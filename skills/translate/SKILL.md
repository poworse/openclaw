---
name: translate
description: Translate text between languages using free translation services. Use when the user asks to translate text, needs language conversion, or wants to understand content in a foreign language. Supports multiple language pairs including Chinese-English, English-Chinese, and many others.
---

# Translation Skill

Translate text between languages using free translation APIs.

## How to Use

### Method 1: MyMemory Translation API (Free, no API key required)

```
web_fetch(url="https://api.mymemory.translated.net/get?q=TEXT&langpair=SOURCE|TARGET", extractMode="text", maxChars=4000)
```

Common language codes:
- `zh-CN` — Chinese (Simplified)
- `zh-TW` — Chinese (Traditional)
- `en` — English
- `ja` — Japanese
- `ko` — Korean
- `fr` — French
- `de` — German
- `es` — Spanish
- `ru` — Russian

### Example: English to Chinese

```
web_fetch(url="https://api.mymemory.translated.net/get?q=Hello+world&langpair=en|zh-CN", extractMode="text")
```

### Example: Chinese to English

```
web_fetch(url="https://api.mymemory.translated.net/get?q=你好世界&langpair=zh-CN|en", extractMode="text")
```

## Tips

- URL-encode the text (use `+` for spaces, `%20` for special characters)
- For longer texts, split into smaller chunks
- The free API has a limit of 500 characters per request
- For better quality with longer texts, consider splitting and translating in parts

## Limitations

- Free tier has daily limits
- Quality may vary for complex sentences
- Not suitable for official/legal documents
