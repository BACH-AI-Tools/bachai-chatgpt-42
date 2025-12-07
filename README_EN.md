# Chatgpt 42 MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Chatgpt 42 API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-chatgpt_42`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Chatgpt 42 API.

- **PyPI Package**: `bach-chatgpt_42`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-chatgpt_42
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-chatgpt_42 bach_chatgpt_42

# 或指定版本
uvx --from bach-chatgpt_42@latest bach_chatgpt_42
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-chatgpt_42

# 运行（命令名使用下划线）
bach_chatgpt_42
```

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-chatgpt_42": {
      "command": "uvx",
      "args": ["--from", "bach-chatgpt_42", "bach_chatgpt_42"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-chatgpt_42": {
      "command": "uvx",
      "args": ["--from", "bach-chatgpt_42", "bach_chatgpt_42"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `ai_to_human__ai_powered`

AI to human ( AI powered)

**端点**: `POST /aitohuman`



---


### `chat_open_ai_compatible`

why not you explore the supported models yourself? 😉😉😉

**端点**: `POST /chat`



---


### `gpt_4_based_chat_bot__fast_response__mata_g_20_ai`

Enjoy GPT 4 at most affordable rate with web access

**端点**: `POST /conversationgpt4`



---


### `gpt_4o`

gpt 4o

**端点**: `POST /gpt4o`



---


### `o3_mini`

try o3mini

**端点**: `POST /o3mini`



---


### `gpt_4o_powerful__accurate_and_real_time_information`

Enjoy GPT4  at most affordable rate  This is an customized version of the GPT 4 with web access. Tone- Precise , Balanced , Creative

**端点**: `POST /gpt4`



---


### `vision__chat_ai___mata_g`

more Vision API on https://rapidapi.com/rphrp1985/api/chatgpt-vision1  access Chat bot with vision capabilities

**端点**: `POST /matagvision`



---


### `llama_33_70b_instruct`

Llama 3 at most affordable price

**端点**: `POST /conversationllama3`



---


### `chatgpt_35`

ChatGPT 3.5

**端点**: `POST /chatgpt`



---


### `deepseek_r1_hosted_in_usa`

Try the new DeepSeek R1 model

**端点**: `POST /deepseekai`



---


### `text_to_image_fast_and_best_results_copy`

TEXT TO IMAGE v3

**端点**: `POST /texttoimage3`



---


### `ping_test`

ping

**端点**: `GET /`



---


### `gpt_4_based_chat_bot__fast_response__mata_g_21_ai`

Enjoy GPT 4 based chatbot at most affordable rate with web access

**端点**: `POST /conversationgpt4-2`



---


### `gpt_4_based_chatbot__mata_g_20_ai_powerful__accurate_with_real_time_data`

Try Our Most Powerful Model with Vision and Image generation support(powered by GPT4).  Just Ask AI to generate image. It will generate image based on conversation. To discuss about image, just paste image link in \

**端点**: `POST /matag2`



---


### `get_bot_details`

GET BOT DETAILS

**端点**: `POST /getbotdetails`



---


### `chat`

select a bot from https://prlabsapi.com/assistants?red=rapidapi get bot id from website and paste here to use the chatbot Note : user id is required for private bots available models : 'matag2.1','matag2.0','matag1.0', llama2-70b, gpt 3.5

**端点**: `POST /chatbotapi`



---


### `whisper_v3`

Powerful and affordable speech recognition.

**端点**: `POST /whisperv3`



---


### `dalle_based_model_for_high_quality_image_generation`

Try Our most powerful Image Model

**端点**: `POST /texttoimage`



---



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
