# Tiktok Unauthorized Api Scraper No Watermark Analytics Feed MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Tiktok Unauthorized Api Scraper No Watermark Analytics Feed API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Tiktok Unauthorized Api Scraper No Watermark Analytics Feed API。

- **PyPI 套件名**: `bach-tiktok_unauthorized_api_scraper_no_watermark_analytics_feed`
- **版本**: 1.0.0
- **傳輸協定**: stdio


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

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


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

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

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



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
