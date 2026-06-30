[Instagram Profile Insights](https://apify.com/techionik9993/instagram-profile-insights?fpr=data)

A high-performance, professional-grade solution for rapid extraction of Instagram profile data. This actor is engineered for speed and precision, allowing you to transform lists of usernames or direct URLs into structured data assets in seconds.

## 🚀 Key Features

- **Dual Input Logic:** Supports both raw usernames and full profile URLs without breaking link integrity.
- **High-Speed Execution:** Built on a lightweight Cheerio architecture for maximum concurrency and low latency.
- **Metric Precision:** Captures exact follower, following, and post counts, including decimal values (e.g., 1.1M).
- **Professional Output:** Delivers a noise-free dataset optimized for immediate analysis or integration.

## 📥 Input Configuration

The actor accepts the following input parameters:

| Field | Type | Description |
| --- | --- | --- |
| **usernames** | Array | List of Instagram handles (e.g., `["zuck", "cristiano"]`). |
| **startUrls** | Array | Specific profile URLs (e.g., `[{"url": "https://instagram.com"}]`). |
| **proxyConfiguration** | Object | Residential proxies are highly recommended for stability. |

## 📤 Dataset Schema

Each scraped profile generates a clean, structured record:

| Field | Type | Description |
| --- | --- | --- |
| **username** | String | The Instagram handle. |
| **followerCount** | String | Total followers (e.g., `107`, `1.1M`). |
| **followingCount** | String | Number of accounts followed. |
| **postsCount** | String | Total number of posts. |
| **url** | String | Clickable direct link to the profile. |

## 📊 Data View Overview

The results are displayed in a specialized **Profile Metrics** table, allowing you to compare account growth and audience size at a glance. All data is exportable in JSON, CSV, or Excel formats.

## 🛡️ Reliability

Designed for developers and marketing teams who need a dependable tool for social media auditing and competitive research without the complexity of browser-based automation.