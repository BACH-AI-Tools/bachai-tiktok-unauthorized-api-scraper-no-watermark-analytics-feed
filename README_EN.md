# Tiktok Unauthorized Api Scraper No Watermark Analytics Feed MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Tiktok Unauthorized Api Scraper No Watermark Analytics Feed API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed`)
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

This is an MCP server for accessing the Tiktok Unauthorized Api Scraper No Watermark Analytics Feed API.

- **PyPI Package**: `bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed bach_tiktok_unauthorized_api_scraper_no_watermark_analytics_feed

# 或指定版本
uvx --from bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed@latest bach_tiktok_unauthorized_api_scraper_no_watermark_analytics_feed
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed

# 运行（命令名使用下划线）
bach_tiktok_unauthorized_api_scraper_no_watermark_analytics_feed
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
    "bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed": {
      "command": "uvx",
      "args": ["--from", "bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed", "bach_tiktok_unauthorized_api_scraper_no_watermark_analytics_feed"],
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
    "bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed": {
      "command": "uvx",
      "args": ["--from", "bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed", "bach_tiktok_unauthorized_api_scraper_no_watermark_analytics_feed"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `get_trending_users_in_specific_country`

Fetch trending users and their most popular post for target country passed as parameter

**端点**: `POST /api/trending_users`



---


### `get_trending_hashtags_for_specific_country`

Endpoint search for trending hashtags for specific country passed as the parameter

**端点**: `POST /api/trending_hashtags`



---


### `find_user_by_sec_user_id_fetch_profile_info_fetch_user_posts`

Endpoint does a sequence of actions under the hood:  1. fetches user stats (total likes, followers, subscriptions, etc.) 2. fetch \

**端点**: `POST /api/search_by_sid`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `build_request_to_find_post_by_link_or_aweme_id`

**Note**: endpoints ending \

**端点**: `POST /api/post_build_request`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `build_request_to_find_users_posts_by_sec_user_id`

**Note**: endpoints ending \

**端点**: `POST /api/posts_by_sid_build_request`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `build_request_to_find_user_and_his_info_by_sec_user_id`

**Note**: endpoints ending \

**端点**: `POST /api/search_by_sid_build_request`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `find_post_by_link_or_aweme_id_fetch_cover_links_metrics_download_links`

Find post data (cover links, metrics, download links, etc.) by post identifier. Takes any of the following post identifiers: - aweme_id - share_link - web_link - short_link  If you mix up link type endpoint will work incorrectly!

**端点**: `POST /api/post`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `find_liked_posts_by_sec_user_id`

Search for post user previously liked (only it the target user allowed this feature in privacy settings)

**端点**: `POST /api/liked`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `find_user_by_username_fetch_profile_info_fetch_user_posts_full`

Endpoint does a sequence of actions under the hood:  1. finds user by \

**端点**: `POST /api/search_full`


**参数**:

- `X-Fields` (string): An optional fields mask



---


### `find_user_by_username_fetch_profile_info_fetch_user_posts_simplified`

Endpoint does a sequence of actions under the hood:  1. finds user by \

**端点**: `POST /api/search`


**参数**:

- `X-Fields` (string): An optional fields mask



---



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
