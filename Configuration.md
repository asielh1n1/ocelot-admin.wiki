# Configuration

Ocelot Admin uses two main configuration files:

- **`appsettings.json`** -- Application settings (authentication, admin panel, CORS)
- **`ocelot.json`** -- Gateway routing configuration (routes, Swagger, aggregation)

## appsettings.json

### Kestrel (Ports & TLS)

```json
{
  "Kestrel": {
    "Endpoints": {
      "Http": { "Url": "http://*:4000" },
      "Https": {
        "Url": "https://*:4001",
        "Certificate": {
          "Path": "certificate.pfx",
          "Password": "your-password"
        }
      }
    }
  }
}
```

### AppSetting Section

The `AppSetting` section contains the core configuration:

```json
{
  "AppSetting": {
    "AllowedCorsOrigins": [],
    "AuthenticationProviders": [ ... ],
    "AdminApi": { ... }
  }
}
```

### CORS

Configure allowed origins. Leave empty to allow all origins:

```json
{
  "AllowedCorsOrigins": ["https://yourdomain.com", "https://app.yourdomain.com"]
}
```

> [!WARNING]
> For production, always specify allowed origins explicitly. An empty array allows all origins.

### Admin API

```json
{
  "AdminApi": {
    "SigningKey": "",
    "Enable": true,
    "AppName": "My Gateway",
    "PrimaryColor": "#03a9f4",
    "LogoUrl": "https://example.com/logo.png"
  }
}
```

| Field | Description |
|---|---|
| `SigningKey` | The symmetric key used to sign and validate the JWTs issued by the admin panel
| `Enable` | Enable/disable the admin API and panel |
| `AppName` | Display name shown in the admin panel |
| `PrimaryColor` | Theme color for the admin panel UI |
| `LogoUrl` | Custom logo URL for the admin panel |
| `AllowPluginUpload` | Allows uploading plugins via the administration panel. |
| `AllowedIps` | Security options that allow access to the administration panel only from configured IP addresses, subnets, or IP ranges. Example ["192.168.1.1", "192.168.1.1-192.168.1.250", "192.168.1.1-250", "192.168.1.0/255.255.255.0"]. |
| `ForwardedHeaders` | Name of the HTTP header used to capture the IP address behind a proxy. |

> [!NOTE]
> The admin panel authenticates with a JWT issued by the backend. The signing key is
> taken from `AppSetting:AdminApi:SigningKey`. There are only two possible cases:
> 1. **`SigningKey` is set** → that key is used to sign and validate admin tokens. Required
>    for multi-instance deployments.
> 2. **`SigningKey` is empty** → a cryptographically random 512-bit key is generated at
>    startup (in memory only). This is the default and is fine for a single instance, but
>    the key is per-process: sessions are invalidated on restart and tokens are not shared
>    with other instances.

### Database Connection

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=identity.db"
  }
}
```

The default SQLite database is created automatically on first startup.

## ocelot.json

This file contains the gateway routing configuration. It's managed through the admin panel, but can also be edited manually.

### Structure

```json
{
  "Routes": [],
  "DynamicRoutes": [],
  "Aggregates": [],
  "SwaggerEndPoints": [],
  "GlobalConfiguration": {
    "BaseUrl": "http://localhost:4000",
    "RequestIdKey": "RequestId"
  }
}
```

See [Routes](/docs/routes) for detailed route configuration.

## Environment Variables

All configuration values can be overridden using environment variables with the `__` separator:

```bash
# Override admin panel name
AppSetting__AdminApi__AppName=My Production Gateway

# Override database connection
ConnectionStrings__DefaultConnection="Data Source=/data/identity.db"
```

> [!WARNING]
> For production, use environment variables or a secret manager for sensitive values like certificate passwords.
