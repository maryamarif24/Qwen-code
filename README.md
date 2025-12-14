# Configuration Guide

This file explains and contains the complete configuration used by the application. Users only need **this single file** to understand and configure the system.

---

## 📦 Full Configuration (Single File)

```json
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "qwen",
      "api_base_url": "https://portal.qwen.ai/v1/chat/completions",
      "api_key": "YOUR_QWEN_ACCESS_TOKEN_HERE",
      "models": [
        "qwen3-coder-plus",
        "qwen3-coder-plus",
        "qwen3-coder-plus"
      ]
    }
  ],
  "Router": {
    "default": "qwen,qwen3-coder-plus",
    "background": "qwen,qwen3-coder-plus",
    "think": "qwen,qwen3-coder-plus",
    "longContext": "qwen,qwen3-coder-plus",
    "longContextThreshold": 60000,
    "webSearch": "qwen,qwen3-coder-plus"
  }
}
```

---

## ⚙️ Configuration Explanation

### Logging

* **LOG**: Enables or disables logging
* **LOG_LEVEL**: Log verbosity (`debug`, `info`, `warning`, `error`)

### Server

* **HOST**: Server host (use `127.0.0.1` for local development)
* **PORT**: Port where the server runs

### API

* **API_TIMEOUT_MS**: Maximum request timeout in milliseconds

### Providers

* **name**: Provider identifier
* **api_base_url**: Provider API endpoint
* **api_key**: ⚠️ Replace with your real API key
* **models**: Allowed models for the provider

### Router

Defines which provider + model is used for different request types:

* **default**: Normal requests
* **background**: Background tasks
* **think**: Reasoning-heavy tasks
* **longContext**: Large input handling
* **longContextThreshold**: Size limit before switching to long-context mode
* **webSearch**: Web search related queries

---

## ✅ How to Use

1. Replace `YOUR_QWEN_ACCESS_TOKEN_HERE` with your API key
2. Save this file
3. Restart the application

---

## 🔐 Security Note

Never commit real API keys to GitHub or public repositories.
