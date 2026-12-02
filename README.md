# Shopee Engagement API

<p align="center">
  <strong>Powerful. Scalable. Developer-Friendly.</strong>
  <br>
  Automate Shopee Engagement Actions Through One Unified API Platform.
  <br><br>
  <a href="https://lumintuscraper.com/api">Website</a> ·
  <a href="https://lumintuscraper.com/api/products/shopee-engagement">Pricing & Subscription</a>
</p>

---

## Overview

**Shopee Engagement API** is a premium API service powered by [Lumintu Scraper](https://lumintuscraper.com/api), designed to simplify and scale Shopee engagement automation.

Access seven dedicated action endpoints through a unified REST API. Whether you need to automate live stream interactions, video engagement, product likes, or shop follows, everything is accessible through straightforward HTTP requests and structured JSON responses.

We handle the underlying proxy infrastructure and anti-bot management, allowing developers to focus on building applications rather than maintaining complex scraping infrastructure.

## Why Choose Lumintu Scraper?

### 1. Unified Action Endpoints

Access seven dedicated endpoints for supported Shopee engagement actions through one API platform.

- 7 Dedicated Action Endpoints
- Unified REST API
- Structured JSON Responses

### 2. Developer-First Integration

Designed for seamless integration into your existing applications, backend systems, and automation workflows.

- Simple HTTP Requests
- JSON-Based Payloads
- API Key Authentication

### 3. Built for Scale

Organize engagement requests across multiple action types with infrastructure designed to support scalable API workflows.

- Scalable API Infrastructure
- Multiple Engagement Services
- Configurable Concurrency

### 4. Managed Proxy & Anti-Bot Infrastructure

We manage the underlying proxy infrastructure and anti-bot handling for you.

No need to configure, purchase, maintain, or manage your own proxy infrastructure.

- Managed Proxy Infrastructure
- Anti-Bot Management
- Infrastructure Maintenance Included

### 5. Success-Based Billing

**Only successful actions consume API credits.**

Failed requests are automatically excluded from successful usage billing, helping you optimize your operational costs.

- No Charge for Failed Requests
- Success-Based Credit Deduction
- Transparent API Usage

---

## Supported Engagement Actions

| Category | Action | Endpoint |
|---|---|---|
| Live | Like Live | `/shopee/action/like_live` |
| Live | Comment Live | `/shopee/action/comment_live` |
| Live | Share Live | `/shopee/action/share_live` |
| Video | Like Video | `/shopee/action/like_video` |
| Video | Comment Video | `/shopee/action/comment_video` |
| Product | Like Product | `/shopee/action/like_product` |
| Shop | Follow Shop | `/shopee/action/follow_shop` |

## Supported Regions

| Country | Code |
|---|---|
| Indonesia | `ID` |
| Taiwan | `TW` |
| Vietnam | `VN` |
| Thailand | `TH` |

---

## API Integration

### Authentication

Every API request requires an API key in the request header.

```http
API-KEY: YOUR_API_KEY
Content-Type: application/json
```

### Base URL

```text
https://lumintuscraper.com/api
```

## Usage Examples

### 1. Like Shopee Live

```bash
curl -X POST "https://lumintuscraper.com/api/shopee/action/like_live" \
-H "API-KEY: YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "session_id": "123456789",
    "country": "ID",
    "cookie": "SPC_*=YOUR_VALUE;"
}'
```

### 2. Comment on Shopee Video

```bash
curl -X POST "https://lumintuscraper.com/api/shopee/action/comment_video" \
-H "API-KEY: YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "post_id": "123456789",
    "comment_text": "Great video!",
    "country": "ID",
    "cookie": "SPC_*=YOUR_VALUE;"
}'
```

### 3. Like Shopee Product

```bash
curl -X POST "https://lumintuscraper.com/api/shopee/action/like_product" \
-H "API-KEY: YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "shop_id": "123456",
    "item_id": "987654321",
    "country": "ID",
    "cookie": "SPC_*=YOUR_VALUE;"
}'
```

### 4. Follow Shopee Shop

```bash
curl -X POST "https://lumintuscraper.com/api/shopee/action/follow_shop" \
-H "API-KEY: YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "shop_id": "123456",
    "country": "ID",
    "cookie": "SPC_*=YOUR_VALUE;"
}'
```

---

## Asynchronous Processing

All engagement requests are processed asynchronously, allowing your application to submit requests without waiting for the entire execution process.

Once a request is accepted, the API returns a unique `request_id` that can be used to retrieve its processing result.

### Example: Accepted Request

```json
{
    "status_code": 202,
    "status": "pending",
    "message": "Request accepted and is being processed",
    "request_id": "87b194ac-d469-45d9-xxxx-xxxxxxxxxxxx",
    "timestamp": "2026-12-03T00:00:00+00:00"
}
```

### Retrieve Action Result

```bash
curl -X GET "https://lumintuscraper.com/api/action/result/YOUR_REQUEST_ID" \
-H "API-KEY: YOUR_API_KEY"
```

### Example: Completed Request

```json
{
    "task_status": "success",
    "status": "success",
    "status_code": 200,
    "request_id": "87b194ac-d469-45d9-xxxx",
    "result": {},
    "message": "Success",
    "elapsed_time": 2.45
}
```

The result endpoint provides execution status, response data, timestamps, processing duration, and service information.

---

## Response Status Codes

| HTTP Code | Description |
|---|---|
| `200` | Request completed |
| `202` | Request accepted and processing |
| `400` | Invalid request parameters |
| `402` | Insufficient API credits |
| `404` | Invalid request ID |
| `410` | Result deleted or credits refunded |
| `500` | Internal server error |

---

## Subscription & Pricing

Shopee Engagement API operates on a flexible credit-based subscription model.

Choose a package based on your application requirements and expected API usage.

| Package | Target |
|---|---|
| **T1** | Starter |
| **T2** | Professional |
| **T3** | Enterprise |

Each subscription includes dedicated credit allocations, API call limits, and concurrency capacity.

For the latest pricing, package specifications, and subscription details:

**[View Shopee Engagement Pricing →](https://lumintuscraper.com/api/products/shopee-engagement)**

---

## Get Started

1. Visit [Lumintu Scraper](https://lumintuscraper.com/api).
2. Create your account.
3. Subscribe to a Shopee Engagement package.
4. Generate your API Key.
5. Start integrating Shopee Engagement API into your application.

---

<p align="center">
  <strong>Powered by Lumintu Scraper</strong>
  <br>
  Premium Infrastructure. Simplified API Integration.
  <br><br>
  <a href="https://lumintuscraper.com/api">lumintuscraper.com</a>
</p>
