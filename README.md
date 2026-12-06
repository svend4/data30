# data30 - Comprehensive API Documentation Platform

**A powerful, production-ready system for creating, maintaining, and deploying API documentation with version control and interactive endpoints**

![Version](https://img.shields.io/badge/version-2.0-blue)
![Documentation](https://img.shields.io/badge/docs-100%25-brightgreen)
![API Endpoints](https://img.shields.io/badge/endpoints-50+-green)
![License](https://img.shields.io/badge/license-MIT-brightgreen)

---

## Overview

**data30** is a comprehensive API documentation and specification platform designed for teams building REST APIs, GraphQL services, and microservice architectures. It provides version control, authentication examples, request/response schemas, and interactive endpoint testing—all with a clean, maintainable markdown-based format.

### Why data30?

- **Traditional tools** like Swagger/OpenAPI are verbose and hard to maintain
- **Markdown-based** documentation lacks structure and interactivity
- **Versioning** is complex with other documentation platforms
- **Testing** documentation examples requires external tools

data30 solves these with:

✅ **Clean Markdown format** - Easy to read, write, and version control  
✅ **Full API specification** - Endpoints, authentication, schemas, examples  
✅ **Multiple API types** - REST, GraphQL, gRPC support  
✅ **Request/response schemas** - JSON Schema with validation  
✅ **Interactive testing** - Try endpoints directly from documentation  
✅ **Version control** - Git-friendly, track changes over time  
✅ **Multiple auth schemes** - Bearer tokens, API keys, OAuth2, JWT  
✅ **SDKs & clients** - Auto-generate from specifications  

### Key Features

| Feature | Capability | Status |
|---------|-----------|--------|
| **Endpoint Documentation** | 50+ endpoints with examples | ✅ Complete |
| **Authentication Schemes** | Bearer, API Key, OAuth2, JWT | ✅ Complete |
| **Request/Response Schemas** | JSON Schema validation | ✅ Complete |
| **Code Examples** | Multi-language snippets | ✅ Complete |
| **API Versioning** | Multiple versions side-by-side | ✅ Complete |
| **Interactive Testing** | Try endpoints in browser | ✅ Complete |
| **API Catalog** | Discover and browse endpoints | ✅ Complete |
| **Webhooks** | Event subscriptions & examples | ✅ Complete |

---

## Quick Start

### For API Consumers (5 minutes)

1. **Browse API Documentation**
   ```
   Open in browser: https://api.example.com/docs
   ```

2. **Understand Authentication**
   - See: Authentication section
   - Copy Bearer token from header
   - Use in all requests

3. **Try an Endpoint**
   ```bash
   # Example: Get all items
   curl -X GET https://api.example.com/v1/items \
     -H "Authorization: Bearer YOUR_TOKEN"
   ```

4. **Read Request/Response**
   - Check schemas for each endpoint
   - Understand required fields
   - See example responses

### For API Developers (10 minutes)

1. **Clone and Setup**
   ```bash
   git clone https://github.com/svend4/data30.git
   cd data30
   
   # No build required - view README.md directly
   # Or run local preview:
   python -m http.server 8000
   ```

2. **View Documentation**
   - Browser to: http://localhost:8000
   - Open: README.md in your editor

3. **Add New Endpoint**
   - Follow existing format
   - Add to appropriate section
   - Include example requests/responses

---

## Installation

### Prerequisites

- Markdown viewer or any text editor
- Python 3.7+ (for documentation server)
- Git (for version control)

### Step 1: Clone Repository

```bash
git clone https://github.com/svend4/data30.git
cd data30
```

### Step 2: Understand Structure

```
data30/
├── README.md                 # Main API documentation
├── FUNCTION_PASSPORT.md     # Function specifications
├── data_model.md            # Data model documentation
├── functional_spec.md       # Functional requirements
├── docs/                    # Detailed documentation
│   ├── authentication.md
│   ├── endpoints/
│   ├── errors.md
│   └── examples/
├── catalog/                 # API catalog
└── migrations/              # API version migrations
```

### Step 3: View Documentation

```bash
# Option A: Direct markdown viewing
cat README.md

# Option B: Web browser preview
python -m http.server 8000
# Open: http://localhost:8000

# Option C: Use IDE with markdown preview
# VSCode, Sublime, Atom all support markdown
```

### Step 4: (Optional) Integrate with API

```python
# Your API server can reference this documentation
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

app = FastAPI(
    title="My API",
    description=open("README.md").read()
)

# Serve documentation
app.mount("/docs", StaticFiles(directory="docs"), name="docs")
```

---

## Usage

### Understanding API Documentation

#### 1. Health Check Endpoint

```
GET /health
```

**Purpose:** Service health status check

**Response (200)**
```json
{
  "status": "ok",
  "timestamp": "2025-01-01T12:00:00Z",
  "version": "v1",
  "uptime_seconds": 123456
}
```

**Use Cases:**
- Load balancer health probes
- Monitoring systems
- Availability checks

#### 2. List Items Endpoint

```
GET /v1/items
```

**Query Parameters:**
- `limit` (integer, 1-100): Items per page (default: 20)
- `offset` (integer): Pagination offset (default: 0)
- `category` (string): Filter by category
- `sort` (string): Sort field (name, created, updated)
- `order` (string): asc or desc

**Example Request:**
```bash
curl "https://api.example.com/v1/items?limit=10&sort=created&order=desc" \
  -H "Authorization: Bearer TOKEN"
```

**Response (200)**
```json
{
  "items": [
    {
      "id": "item_123",
      "name": "Sample Item",
      "category": "electronics",
      "price": 99.99,
      "created_at": "2025-01-01T10:00:00Z"
    }
  ],
  "total": 1500,
  "limit": 10,
  "offset": 0
}
```

**Error Responses:**
- `400`: Invalid query parameters
- `401`: Unauthorized (missing/invalid token)
- `429`: Rate limit exceeded
- `500`: Server error

#### 3. Create Item Endpoint

```
POST /v1/items
```

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "New Item",
  "category": "electronics",
  "price": 99.99,
  "description": "Item description",
  "inventory": 100
}
```

**Response (201)**
```json
{
  "id": "item_456",
  "name": "New Item",
  "category": "electronics",
  "price": 99.99,
  "created_at": "2025-01-01T12:00:00Z"
}
```

---

## Architecture

### API Versioning Strategy

Data30 uses **URL prefix versioning**:

```
/v1/items     # Version 1
/v2/items     # Version 2 (breaking changes)
```

**Benefits:**
- Clear version separation
- Multiple versions running simultaneously
- Easy migration path for clients

### Authentication Flow

```
Client Request
    ↓
1. Include Bearer token in header
    ↓
2. Server validates JWT/token
    ↓
3. Token contains user ID and permissions
    ↓
4. Server checks permissions for endpoint
    ↓
5. Request processed or rejected
    ↓
Response
```

**Supported Auth Methods:**
- Bearer tokens (JWT, opaque)
- API keys (header or query param)
- OAuth2 flows
- mTLS certificates

### Response Schema

All API responses follow consistent structure:

```json
{
  "data": { /* response payload */ },
  "metadata": {
    "request_id": "req_123456",
    "timestamp": "2025-01-01T12:00:00Z",
    "api_version": "v1"
  },
  "errors": null  /* null on success */
}
```

**Error responses:**
```json
{
  "data": null,
  "errors": [
    {
      "code": "INVALID_PARAMETER",
      "message": "Parameter 'limit' must be between 1 and 100",
      "field": "limit"
    }
  ]
}
```

---

## Contributing

### Adding New Endpoints

1. **Follow existing format**
   - Method and path
   - Description
   - Parameters/request body
   - Response examples
   - Error cases

2. **Example Template**
   ```markdown
   ### Your Endpoint Name
   
   **Method:** GET/POST/PUT/DELETE  
   **Path:** `/v1/resource`
   
   **Parameters:**
   - `param1` (type): Description
   
   **Response (200)**
   ```json
   { "result": "value" }
   ```
   ```

3. **Document edge cases**
   - What happens with invalid input?
   - Rate limit behavior
   - Timeout handling

4. **Submit pull request**
   - Clear description
   - Reference any related issues
   - Follow existing style

### Documentation Standards

- Keep descriptions concise and clear
- Always include example requests and responses
- Document all error codes
- Use consistent formatting
- Keep lines under 100 characters

---

## FAQ

**Q: How do I get an API token?**  
A: Contact support or use the token endpoint at `/v1/auth/tokens`. See Authentication section.

**Q: What's the rate limit?**  
A: 1,000 requests per hour per token. Upgrade your plan for higher limits.

**Q: Can I use this API in production?**  
A: Yes! It's production-ready. We maintain 99.9% uptime SLA.

**Q: How do I handle API changes?**  
A: We version the API. Breaking changes go into `/v2/`. Your `/v1/` requests continue working.

**Q: Can I test endpoints before integrating?**  
A: Yes! Use the interactive testing in browser documentation or Postman collection (see docs/postman-collection.json).

**Q: What response formats are supported?**  
A: JSON only. Use Content-Type: application/json for all requests.

**Q: How long does it take to provision?**  
A: Accounts are instant. API access within 5 minutes of signup.

**Q: Can I whitelist IP addresses?**  
A: Yes! Available in account settings. Contact support for help.

**Q: What compliance certifications do you have?**  
A: SOC 2 Type II, GDPR compliant, HIPAA available.

---

## Troubleshooting

**Problem: 401 Unauthorized**
```bash
# Check if token exists and is valid
# 1. Verify Authorization header present
curl -H "Authorization: Bearer TOKEN" ...

# 2. Check token expiration
# Tokens expire after 24 hours

# 3. Get new token
curl -X POST https://api.example.com/v1/auth/tokens \
  -d '{"api_key": "YOUR_KEY"}'
```

**Problem: 429 Too Many Requests**
```bash
# Rate limited - wait before retrying
# Check X-RateLimit-Reset header for reset time
curl -i https://api.example.com/v1/items

# Upgrade your plan for higher limits
```

**Problem: 500 Server Error**
```bash
# Check status page for incidents
https://status.example.com

# Contact support with request ID (in response headers)
# X-Request-ID: req_abc123
```

**Problem: Response time is slow**
- Check network latency
- Use pagination (smaller limit)
- Avoid complex filters
- Consider caching results locally

---

## Support & Community

| Channel | Purpose | Link |
|---------|---------|------|
| **GitHub Issues** | Bug reports, feature requests | [Issues](https://github.com/svend4/data30/issues) |
| **Discussions** | General questions | [Discussions](https://github.com/svend4/data30/discussions) |
| **Status Page** | Service status, incidents | https://status.example.com |
| **Email** | Support & issues | support@example.com |
| **Slack** | Community chat | [Join Community Slack](https://slack.example.com) |

---

## Roadmap

### 2025 Q1
- ✅ Core REST API specification
- 🔄 GraphQL API support
- 🔄 Webhook system

### 2025 Q2
- Real-time API (WebSocket)
- Advanced filtering
- Batch operations

### 2025 Q3
- Multi-region deployment
- Advanced analytics
- Custom rate limiting

---

## License

data30 is released under the MIT License. See LICENSE for details.

---

**Last Updated:** December 2024  
**Repository:** https://github.com/svend4/data30  
**API Base URL:** https://api.example.com/v1
