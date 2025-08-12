# Durable Object Temporary Storage

A Cloudflare Worker that provides temporary storage with automatic cleanup using Durable Objects. Perfect for storing temporary data that expires after 12 hours.

## Features

- 🔒 **Secure**: POST requests require secret key authentication
- ⏰ **Auto-cleanup**: Data automatically expires after 12 hours
- 🏗️ **Durable**: Uses Cloudflare Durable Objects with SQLite storage
- 🆓 **Free tier compatible**: Optimized for Cloudflare's free plan
- 🚀 **Fast**: Global edge deployment with Cloudflare Workers

## API Endpoints

### Store Data (POST)

Store temporary data with a unique run ID:

```bash
POST /
Content-Type: application/json

{
  "run_id": "your-unique-identifier",
  "value": "data-to-store",
  "secret": "your-secret-key"
}
```

**Response:**

- `200 OK`: `{"success": true}`
- `400 Bad Request`: `{"error": "Missing required fields"}`
- `403 Forbidden`: `{"error": "Unauthorized"}`
- `500 Internal Server Error`: `{"error": "error message"}`

### Retrieve Data (GET)

Retrieve stored data by run ID:

```bash
GET /?run_id=your-unique-identifier
```

**Response:**

- `200 OK`: `{"value": "stored-data"}`
- `400 Bad Request`: `{"error": "Missing run_id"}`
- `404 Not Found`: `{"error": "Not found"}` or `{"error": "Expired"}`

## Setup & Deployment

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)
- [Cloudflare account](https://dash.cloudflare.com/sign-up)
- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/)

### Installation

1. **Clone and install dependencies:**

   ```bash
   cd durable-object-tmp-storage
   npm install
   ```

2. **Set up your secret key:**

   ```bash
   wrangler secret put SECRET_KEY
   # Enter your secret key when prompted
   ```

3. **Set up workers.dev subdomain (one-time):**

   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
   - Navigate to Workers & Pages
   - This creates your `workers.dev` subdomain automatically

4. **Deploy to Cloudflare:**
   ```bash
   npm run deploy
   ```

### Local Development

```bash
# Start local development server
npm run dev

# Run tests
npm test
```

## Usage Examples

### Store Data

```bash
# Linux/macOS (with SSL workaround for OpenSSL 3.0+)
OPENSSL_CONF=/dev/null curl -X POST https://your-worker.your-subdomain.workers.dev \
  -H "Content-Type: application/json" \
  -d '{
    "run_id": "session-123",
    "value": "temporary user session data",
    "secret": "your-secret-key"
  }'

# Windows PowerShell
$env:OPENSSL_CONF = "/dev/null"
curl -X POST https://your-worker.your-subdomain.workers.dev `
  -H "Content-Type: application/json" `
  -d '{"run_id": "session-123", "value": "temporary data", "secret": "your-secret-key"}'
```

### Retrieve Data

```bash
# Linux/macOS
OPENSSL_CONF=/dev/null curl "https://your-worker.your-subdomain.workers.dev?run_id=session-123"

# Windows PowerShell
$env:OPENSSL_CONF = "/dev/null"
curl "https://your-worker.your-subdomain.workers.dev?run_id=session-123"
```

## SSL Configuration Note

If you encounter SSL handshake errors with curl (common with OpenSSL 3.0+), use:

```bash
export OPENSSL_CONF=/dev/null
```

This resolves compatibility issues between newer OpenSSL versions and Cloudflare's SSL configuration.

## Use Cases

- **Temporary session storage** for multi-step processes
- **Build artifacts** that expire automatically
- **One-time data sharing** between services
- **Cache invalidation** with automatic cleanup
- **Temporary API keys** or tokens

## Architecture

- **Frontend**: Cloudflare Worker handles HTTP requests
- **Storage**: Durable Objects provide persistent, distributed storage
- **Database**: SQLite (free tier compatible)
- **Cleanup**: Automatic expiration check on data retrieval

## Configuration

The worker is configured via `wrangler.jsonc`:

- **Durable Objects**: Handles persistent storage
- **Migrations**: SQLite classes for free tier compatibility
- **Secrets**: Environment variables for authentication

## Development

### Project Structure

```
durable-object-tmp-storage/
├── src/
│   └── index.ts          # Main worker code
├── test/
│   ├── index.spec.ts     # Tests
│   └── env.d.ts          # Test environment types
├── public/               # Static assets (optional)
├── wrangler.jsonc        # Cloudflare configuration
└── package.json          # Dependencies and scripts
```

### Available Scripts

- `npm run dev` - Start local development server
- `npm run deploy` - Deploy to Cloudflare
- `npm test` - Run test suite
- `npm run cf-typegen` - Generate TypeScript types

## Security

- All POST requests require secret key authentication
- Data is automatically cleaned up after 12 hours
- No persistent storage of sensitive data
- Uses Cloudflare's security infrastructure

## Limitations

- **Data size**: Limited by Durable Objects storage limits
- **Expiration**: Fixed 12-hour expiration (not configurable)
- **Concurrency**: Per-run_id operations are serialized
- **Free tier**: Uses SQLite classes (upgrade to standard classes for production)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:

- Check [Cloudflare Workers documentation](https://developers.cloudflare.com/workers/)
- Review [Durable Objects guide](https://developers.cloudflare.com/durable-objects/)
- Open an issue in this repository
