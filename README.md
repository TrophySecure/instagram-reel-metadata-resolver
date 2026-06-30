[Instagram Reel Metadata Resolver](https://apify.com/painteau/instagram-reel-metadata-resolver?fpr=data)

# 📸 Instagram Reel Metadata Resolver

## ℹ️ Overview

The Instagram Reel Metadata Resolver is a focused tool designed to extract essential metadata from public Instagram Reels. It provides direct access to video CDN URLs, captions, and identification codes without requiring authentication or complex setups. This actor is perfect for developers, archivists, and content curators who need a lightweight and reliable way to resolve Instagram Reel links into usable data.

## ✨ Features

- 🚀 **Instant Metadata Extraction**: Retrieves shortcodes, descriptions, and original URLs.
- 📹 **Direct Media Access**: Provides the public CDN URL of the video content.
- 🔒 **Privacy Focused**: No Instagram login or account required.
- ⚡ **Lightweight Output**: Returns clean, focused JSON data without unnecessary bloat.
- 🤖 **Automation Ready**: Designed for easy integration into existing workflows.

## 📤 Output Fields

| Field Name | Type | Description |
| --- | --- | --- |
| `shortcode` | String | Unique identifier for the Instagram Reel |
| `description` | String | Full caption/description of the post |
| `cdn_url` | String | Direct link to the video file on Instagram's CDN |
| `original_url` | String | The original public URL of the Reel |

## 💡 Possible Usage of the Actor

- 🏛️ **Content Archiving**: Save metadata and media links for digital preservation.
- 📊 **Social Media Monitoring**: Track specific reels and their descriptions.
- 💎 **Data Enrichment**: Add video links and captions to your existing datasets.
- ⚙️ **Automation Workflows**: Trigger actions based on Reel content or captions.

## 📄 Example Output

```
{
  "shortcode": "DDb5uxNyWa9",
  "description": "Haru biru di balik perayaan 1 juta penonton Gaung Merah SeGALAnya!...",
  "cdn_url": "https://scontent.cdninstagram.com/v/t50.2886-16/...",
  "original_url": "https://www.instagram.com/reel/DDb5uxNyWa9/"
}
```

## 📥 Input Parameters

| Field | Type | Description |
| --- | --- | --- |
| `instagramUrl` | String | **Required**. The public URL of the Instagram Reel to resolve. |
| `timeoutMs` | Number | Optional. Maximum time to wait for the result (default: 20000ms). |