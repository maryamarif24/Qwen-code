# Configuration Guide

This configuration file controls logging, server settings, AI providers, and routing behavior for the application.

---

## 📄 Overview

This JSON file defines:

* Server host and port
* Logging behavior
* API timeout settings
* AI provider credentials
* Model routing rules

---

## ⚙️ General Settings

```json
"LOG": true
```

Enables or disables application logging.

```json
"LOG_LEVEL": "info"
```

Sets the logging level (`debug`, `info`, `warning`, `error`).

```json
"HOST": "127.0.0.1"
```

Specifies the server host (localhost by default).

```json
"PORT": 3456
```

Port on which the server will run.

```json
"API_TIMEOUT_MS": 600000
```

Maximum API request timeout in milliseconds (600 seconds).

---

## 🔌 Providers

```json
"Providers": [ { ... } ]
```

Defines external AI providers used by the system.

### Qwen Provider

```json
"name": "qwen"
```

Provider identifier.

```json
"api_base_url": "https://portal.qwen.ai/v1/chat/completions"
```

Base URL for Qwen API requests.

```json
"api_key": "YOUR_QWEN_ACCESS_TOKEN_HERE"
```

⚠️ Replace this with your actual Qwen API key.

```json
"models": ["qwen3-coder-plus"]
```

List of available models for this provider.

---

## 🧭 Router Configuration

Controls which provider and model are used for different tasks.

```json
"default": "qwen,qwen3-coder-plus"
```

Used for standard requests.

```json
"background": "qwen,qwen3-coder-plus"
```

Used for background or async tasks.

```json
"think": "qwen,qwen3-coder-plus"
```

Used for reasoning-intensive tasks.

```json
"longContext": "qwen,qwen3-coder-plus"
```

Used when handling large context inputs.

```json
"longContextThreshold": 60000
```

Context length (tokens/characters) after which `longContext` routing is applied.

```json
"webSearch": "qwen,qwen3-coder-plus"
```

Used for web-search–related queries.

---

## ✅ Setup Checklist

* Replace `YOUR_QWEN_ACCESS_TOKEN_HERE` with a valid API key
* Ensure the selected port is free
* Adjust timeout and log level if needed

---

## 📝 Notes

* Do not commit real API keys to version control
* Restart the server after changing this file
