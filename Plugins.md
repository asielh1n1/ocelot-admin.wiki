# Creating a Plugin for Ocelot Admin

A complete guide for developers: from an empty project to a deployed plugin.

**Contract package:** [`ocelot-admin-plugin`](https://www.nuget.org/packages/ocelot-admin-plugin/) on nuget.org

Everything in this guide assumes you consume the contract **exclusively** through that
NuGet package. There is no project reference to the gateway source tree and no manual DLL
copying.

## 1. What a plugin is

A plugin is a .NET class library (`.dll`) that hooks into the gateway request pipeline.

Technically, every plugin is:

- A **`DelegatingHandler`** -- so Ocelot can insert it into the HTTP pipeline.
- An **`IPlugin`** -- so the host can discover it and read its metadata.

The host discovers plugins at startup by scanning the `Plugins/` directory, loads them
into the process, and registers them as Ocelot delegating handlers.

**Plugins are isolated from the host.** A plugin cannot access the host's database, its
`IServiceProvider`, its `IConfiguration`, or any host service. It receives only a small
read-only configuration bag (`PluginMetadata`) and is responsible for creating everything
it needs (connections, HTTP clients, caches) itself.

---

## 2. Prerequisites

| Requirement | Notes |
|---|---|
| .NET SDK 10.0 | `dotnet --version` must report 10.x |
| [`ocelot-admin-plugin`](https://www.nuget.org/packages/ocelot-admin-plugin/) NuGet package | The contract library, published on nuget.org |
| Access to the host's `Plugins/` directory | To deploy |

> **Plugin project reference:** always consume the contract through the NuGet package
> [`ocelot-admin-plugin`](https://www.nuget.org/packages/ocelot-admin-plugin/).
> Do not add a project reference to the gateway source tree, and do not copy
> `ApiGateway.Contracts.dll` by hand.

---

## 3. Creating the project

### 3.1 Scaffold the project

```bash
mkdir MyPlugin
cd MyPlugin
dotnet new classlib -n MyPlugin -f net10.0
cd MyPlugin
rm Class1.cs          # remove the default file
```

### 3.2 Add the contract package

The only supported way to obtain the contract is the published NuGet package:

- Package page: <https://www.nuget.org/packages/ocelot-admin-plugin/>
- Package ID: `ocelot-admin-plugin`

```bash
# Latest stable
dotnet add package ocelot-admin-plugin

# Or pin an exact version
dotnet add package ocelot-admin-plugin --version 1.0.0
```

Check which versions are available:

```bash
dotnet package search ocelot-admin-plugin --source https://api.nuget.org/v3/index.json
```

### 3.3 Edit the `.csproj` -- **this step is mandatory**

`dotnet add package` does **not** add the required attributes. Open `MyPlugin.csproj` and
make it look exactly like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="ocelot-admin-plugin" Version="1.0.0">
      <ExcludeAssets>runtime</ExcludeAssets>
      <Private>false</Private>
    </PackageReference>
  </ItemGroup>

</Project>
```

### Why `ExcludeAssets` and `Private` are mandatory

| Attribute | Effect | If missing |
|---|---|---|
| `ExcludeAssets="runtime"` | Does not copy `ApiGateway.Contracts.dll` to the output | The plugin ships its own copy of the contract |
| `Private="false"` | Does not propagate the assembly to the host | Same problem |

If the plugin ships its own copy, the host ends up with **two assemblies with the same
name** loaded in the process. Types from different assembly instances are never equal, so
`typeof(IPlugin).IsAssignableFrom(type)` returns `false` and the plugin is silently
skipped.

The result is easy to misread as "the plugin did not load": the DLL is present in
`Plugins/`, yet nothing happens. Always verify the output directory in step
[12.2](#122-verify-isolation----before-copying-anything).

The host also defends against this: if it finds `ApiGateway.Contracts.dll` in `Plugins/`,
it logs a warning and skips it.

### 3.4 Confirm the reference resolves correctly

```bash
dotnet restore
dotnet build
```

If `dotnet build` reports `The type or namespace name 'Contracts' does not exist in the
namespace 'ApiGateway'`, the package was not restored. Confirm the package ID is
`ocelot-admin-plugin` and that nuget.org is an enabled source:

```bash
dotnet nuget list source
```

---

## 4. The `IPlugin` contract

```csharp
namespace ApiGateway.Contracts;

public interface IPlugin
{
    string Name { get; }
    bool IsGlobal { get; }

    Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
        => Task.CompletedTask;

    Task ShutdownAsync(CancellationToken cancellationToken)
        => Task.CompletedTask;
}
```

| Member | Required | Purpose |
|---|---|---|
| `Name` | **Yes** | Display name in the admin panel. Also the key used to locate the plugin's configuration section |
| `IsGlobal` | **Yes** | `true` = runs on every route; `false` = only on routes that reference it |
| `InitializeAsync` | No | One-time setup at startup. Default: no-op |
| `ShutdownAsync` | No | Graceful teardown, called in reverse order. Default: no-op |

`Name` and `IsGlobal` must be **properties** with a public getter. The host reads them to
build its plugin registry.

---

## 5. Your first plugin

The simplest possible plugin -- no configuration, no initialization:

```csharp
using System.Net.Http;
using ApiGateway.Contracts;

namespace MyPlugin;

public sealed class RequestIdPlugin : DelegatingHandler, IPlugin
{
    public string Name => "Request ID";
    public bool IsGlobal => true;

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        if (!request.Headers.Contains("X-Request-Id"))
            request.Headers.TryAddWithoutValidation("X-Request-Id", Guid.NewGuid().ToString("N"));

        return await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
    }
}
```

That's a complete, working plugin. Nothing else is needed.

### Rules inside `SendAsync`

| Rule | Reason |
|---|---|
| Always call `base.SendAsync(...)` | Otherwise the request never reaches the downstream service (unless you intend to short-circuit) |
| Use `ConfigureAwait(false)` | The pipeline does not need the original context |
| Never block with `.Result` / `.Wait()` | Deadlocks under load |
| Do not mutate `request` after calling `base` | It has already been sent |
| Do not store per-request state in fields | Handler instances are shared across requests |

---

## 6. Reading configuration with `PluginMetadata`

### 6.1 Where configuration lives

Configuration lives in a **top-level** section of `appsettings.json` named
`PluginMetadata`, keyed by the plugin's `Name`:

```json
{
  "PluginMetadata": {
    "Request ID": {
      "HeaderName": "X-Request-Id",
      "OverwriteExisting": "false"
    }
  }
}
```

> **Note:** `PluginMetadata` is a **root** section, not nested inside `AppSetting`.
> If you nest it, the plugin will receive an empty configuration bag.

The host also accepts the **class name** as a fallback key, for when the display name
contains characters that are inconvenient in configuration:

```json
"PluginMetadata": {
  "RequestIdPlugin": { "HeaderName": "X-Request-Id" }
}
```

### 6.2 Environment variables

In containers, map the hierarchy with a double underscore. Spaces in key names are
allowed:

```bash
PluginMetadata__Request_ID__HeaderName=X-Request-Id
PluginMetadata__Request_ID__OverwriteExisting=false
```

Prefer this over committing secrets to `appsettings.json`.

### 6.3 The `PluginMetadata` API

| Member | Returns | Use for |
|---|---|---|
| `PluginName` | `string` | Log prefixes, error messages |
| `Values` | `IReadOnlyDictionary<string, string?>` | Raw access |
| `Keys` | `IEnumerable<string>` | Diagnostics |
| `Get(key)` | `string?` | Optional values |
| `GetRequired(key)` | `string?` -- `null` if missing **or empty** | Mandatory values |
| `GetOrDefault(key, fallback)` | `string` | Values with a sensible default |
| `GetBool(key, fallback)` | `bool` | Flags |
| `GetInt(key, fallback)` | `int` | Numbers |
| `Has(key)` | `bool` | Check presence without reading |

Lookup is **case-insensitive**.

### 6.4 Validate mandatory configuration

```csharp
public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
{
    var headerName = metadata.GetRequired("HeaderName")
        ?? throw new InvalidOperationException(
            $"'{metadata.PluginName}' requires 'PluginMetadata:{metadata.PluginName}:HeaderName'. " +
            $"Received keys: [{string.Join(", ", metadata.Keys)}]");

    _headerName = headerName;
    return Task.CompletedTask;
}
```

The `metadata.Keys` part is worth copying: when the section is missing it tells you
*"Received keys: []"* instead of failing with an opaque null.

---

## 7. The two-instance problem (**important**)

This is the single most common source of bugs. Read it carefully.

### What happens

```
1. Host scans Plugins/                    -> finds MyPlugin
2. Host calls InitializeAsync             -> creates instance A
3. A request arrives
4. Ocelot resolves MyPlugin from DI       -> creates instance B
5. SendAsync runs on instance B
```

**`InitializeAsync` runs on instance A. `SendAsync` runs on instance B.** They are
different objects. State stored in instance fields during initialization is gone.

Ocelot may create **several** instance-B objects (one per route, plus pooling), and it
never calls `InitializeAsync` on any of them.

### The fix: store shared state in `static` fields

```csharp
public sealed class RequestIdPlugin : DelegatingHandler, IPlugin
{
    // static: shared by every instance Ocelot creates
    private static string _headerName = "X-Request-Id";
    private static bool _overwrite;

    public string Name => "Request ID";
    public bool IsGlobal => true;

    public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
    {
        _headerName = metadata.GetOrDefault("HeaderName", _headerName);
        _overwrite = metadata.GetBool("OverwriteExisting", false);
        return Task.CompletedTask;
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        // _headerName here comes from configuration, despite being another instance
        if (_overwrite || !request.Headers.Contains(_headerName))
            request.Headers.TryAddWithoutValidation(_headerName, Guid.NewGuid().ToString("N"));

        return await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
    }
}
```

### Quick reference

| State | Where to store |
|---|---|
| Configuration values | `static` field |
| Shared connection pool / data source | `static` field (encapsulated, see 8.3) |
| Per-request data | **Parameter or local variable only** |
| Request counters | `static` with `Interlocked` |

> Instance fields are safe **only** if you never write them in `InitializeAsync`.

---

## 8. Initialization patterns

### 8.1 No initialization (most plugins)

Omit `InitializeAsync` entirely when there is nothing to set up.

```csharp
public sealed class AddServerHeaderPlugin : DelegatingHandler, IPlugin
{
    public string Name => "Server Header";
    public bool IsGlobal => true;

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var response = await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
        response.Headers.TryAddWithoutValidation("X-Gateway", "ocelot-admin");
        return response;
    }
}
```

### 8.2 Configuration only (recommended default)

Read and validate values at startup, so a typo fails immediately instead of on the first
request:

```csharp
public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
{
    _headerName = metadata.GetRequired("HeaderName")
        ?? throw new InvalidOperationException("HeaderName is required.");
    return Task.CompletedTask;
}
```

### 8.3 Configuration + external resource

For a database, a Redis connection, or anything expensive: separate *"read configuration"*
from *"open the connection"*.

```csharp
public sealed class PostgresCachePlugin : DelegatingHandler, IPlugin
{
    public string Name => "PostgreSQL Cache";
    public bool IsGlobal => true;

    private static readonly CacheRuntime Runtime = new();

    public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
        => Runtime.ConfigureAsync(metadata, cancellationToken);

    public Task ShutdownAsync(CancellationToken cancellationToken)
        => Runtime.ShutdownAsync(cancellationToken);

    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken cancellationToken)
        => Runtime.SendAsync(request, cancellationToken);
}

internal sealed class CacheRuntime
{
    private readonly SemaphoreSlim _lock = new(1, 1);
    private string? _connectionString;
    private NpgsqlDataSource? _dataSource;

    public async Task ConfigureAsync(PluginMetadata metadata, CancellationToken ct)
    {
        _connectionString = metadata.GetRequired("ConnectionString")
            ?? throw new InvalidOperationException(
                $"'{metadata.PluginName}' requires 'ConnectionString'.");
    }

    private async Task<NpgsqlDataSource> GetDataSourceAsync(CancellationToken ct)
    {
        if (_dataSource != null) return _dataSource;

        await _lock.WaitAsync(ct);
        try
        {
            if (_dataSource != null) return _dataSource;

            var ds = NpgsqlDataSource.Create(_connectionString!);
            await using var cmd = ds.CreateCommand("""
                CREATE TABLE IF NOT EXISTS gateway_cache (
                    key        text PRIMARY KEY,
                    value      bytea,
                    expires_at timestamptz
                );
                """);
            await cmd.ExecuteNonQueryAsync(ct);
            _dataSource = ds;
            return ds;
        }
        finally { _lock.Release(); }
    }

    public async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        var ds = await GetDataSourceAsync(ct);
        // ... cache logic ...
        return await new HttpClient().SendAsync(request, ct);
    }

    public async Task ShutdownAsync(CancellationToken ct)
    {
        if (_dataSource != null) await _dataSource.DisposeAsync();
        _dataSource = null;
    }
}
```

**Why split it?** Configuration errors fail at startup (fast feedback), while a database
that is temporarily down does not prevent the gateway from serving other routes.

> **Caution with `Lazy<Task<T>>`:** it caches the exception permanently. If the first
> connection attempt fails, every later request fails too until the process restarts.
> The pattern above retries naturally because `_dataSource` stays `null` on failure.

### 8.4 Initialization order and failure

- `InitializeAsync` runs **after** the host database is migrated and **before** the
  first request.
- Plugins initialize in **discovery order**; `ShutdownAsync` runs in **reverse** order.
- **Throwing from `InitializeAsync` aborts application startup.** This is deliberate: a
  plugin that cannot initialize would otherwise fail on every single request.

If your plugin is genuinely optional, catch inside and log instead:

```csharp
public async Task InitializeAsync(PluginMetadata metadata, CancellationToken ct)
{
    try { await ConnectAsync(metadata, ct); }
    catch (Exception ex)
    {
        _disabled = true;
        Console.Error.WriteLine($"[{metadata.PluginName}] disabled: {ex.Message}");
    }
}
```

---

## 9. Global vs. per-route plugins

### `IsGlobal => true`

Runs on **every** route. Use for cross-cutting concerns:

- Correlation IDs
- Request/response logging
- Authentication enrichment
- Response headers

### `IsGlobal => false`

Runs **only** on routes that list it in their `DelegatingHandlers` array:

```json
{
  "UpstreamPathTemplate": "/api/orders",
  "DelegatingHandlers": ["OrderCacheHandler"]
}
```

Note the value is the **class name**, not the display name.

Use for route-specific behavior:

- Caching for one expensive endpoint
- Payload transformation for a specific API
- Maintenance-mode blocking of a subset of routes

---

## 10. Short-circuiting a request

To answer without calling the downstream service, skip `base.SendAsync`:

```csharp
public sealed class MaintenancePlugin : DelegatingHandler, IPlugin
{
    public string Name => "Maintenance Mode";
    public bool IsGlobal => false;

    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken cancellationToken)
    {
        var response = new HttpResponseMessage(HttpStatusCode.ServiceUnavailable)
        {
            Content = new StringContent(
                """{"status":"error","message":"Temporarily unavailable"}""",
                Encoding.UTF8,
                "application/json"),
            RequestMessage = request
        };

        return Task.FromResult(response);   // no base.SendAsync call
    }
}
```

Set `RequestMessage = request` so the response is correlated correctly.

---

## 11. Error handling

### Exceptions thrown in `SendAsync`

They propagate up to Ocelot, which converts them into a `500` response. That is usually
what you want. To customize the response instead:

```csharp
protected override async Task<HttpResponseMessage> SendAsync(
    HttpRequestMessage request, CancellationToken cancellationToken)
{
    try
    {
        return await base.SendAsync(request, cancellationToken).ConfigureAwait(false);
    }
    catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
    {
        throw;   // client disconnected: do not swallow
    }
    catch (Exception ex)
    {
        return new HttpResponseMessage(HttpStatusCode.BadGateway)
        {
            Content = new StringContent(
                $$"""{"status":"error","message":"{{ex.GetType().Name}}"}""",
                Encoding.UTF8, "application/json"),
            RequestMessage = request
        };
    }
}
```

### Logging

The contract does **not** expose the host's `ILogger` -- that would couple plugins to
`Microsoft.Extensions.Logging`. Use `Console.Error.WriteLine` with the plugin name as a
prefix, or route logs through the standard output stream that the host already collects:

```csharp
Console.Error.WriteLine($"[{Name}] upstream returned {response.StatusCode}");
```

Never log secrets, tokens, or full request bodies.

---

## 12. Deploying the plugin

### 12.1 Build

```bash
dotnet build -c Release
```

### 12.2 Verify isolation -- **before copying anything**

```bash
# Linux / macOS
ls bin/Release/net10.0/*.dll

# PowerShell
Get-ChildItem bin/Release/net10.0/*.dll | Select-Object -ExpandProperty Name
```

Expected output:
```
MyPlugin.dll
```

If `ApiGateway.Contracts.dll` appears, your `.csproj` is missing
`ExcludeAssets`/`Private`. **Fix it before deploying.**

### 12.3 Copy to the host

```bash
cp bin/Release/net10.0/MyPlugin.dll /path/to/gateway/Plugins/
```

Copy any dependency DLLs your plugin needs (for example `Npgsql.dll`), but **never** the
contract assembly or the host assembly.

The contract (`ApiGateway.Contracts.dll`) is already present in the host because the
gateway itself references it. That is exactly why the NuGet reference must carry
`ExcludeAssets="runtime"` and `Private="false"`: the plugin must reuse the host's copy,
never bring its own.

### 12.4 Configure

Add your section to the host's `appsettings.json`, or set environment variables:

```json
{
  "PluginMetadata": {
    "Request ID": {
      "HeaderName": "X-Request-Id"
    }
  }
}
```

### 12.5 Restart the host

Plugins are loaded **only at startup**. Copying a DLL while the process runs has no
effect.

---

## 13. Verifying it works

### 13.1 Check the logs

With `"ApiGateway": "Information"` the host logs:

```
Loaded plugin Request ID (RequestIdPlugin) v1.0.0.0, global: True
Plugin Request ID ready in 3 ms
Loaded 1 plugin(s) from /app/Plugins
```

If you see `does not implement IPlugin` or `Plugin ... was skipped`, go to section 14.

### 13.2 Check the admin panel

The plugin appears in the admin UI's handler selector (endpoint editor -> *Delegating
Handlers*). This confirms `Name` is being read correctly.

### 13.3 Check at runtime

```bash
curl -i http://localhost:4000/api
```

To make the effect visible on the response, add a response header in `SendAsync`:

```csharp
response.Headers.TryAddWithoutValidation("X-MyPlugin-Ran", "true");
```

---

## 14. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `/Plugins` empty in logs, no plugin messages | `Plugins/` directory does not exist or is empty | Create it and copy the DLL |
| `does not implement IPlugin` | Compiled against the old contract (duck typing) | Recompile referencing the `ocelot-admin-plugin` NuGet package |
| `Skipping ApiGateway.Contracts.dll` | The plugin shipped its own copy | Add `ExcludeAssets="runtime"` and `Private="false"` to the `PackageReference` |
| `Package ocelot-admin-plugin is not found` | nuget.org not enabled or version does not exist | `dotnet nuget list source`; check <https://www.nuget.org/packages/ocelot-admin-plugin/> |
| `The type or namespace name 'Contracts' does not exist` | Package not restored | `dotnet restore`, then rebuild |
| Plugin loaded but `SendAsync` never runs | `IsGlobal = false` and no route references it | Set `IsGlobal => true`, or add the class name to `DelegatingHandlers` |
| Configuration values are empty | Section not found or nested under `AppSetting` | Move `PluginMetadata` to the **root** of `appsettings.json` |
| Configuration works once, then is lost | `InitializeAsync` wrote instance fields | Use `static` fields (section 7) |
| `InitializeAsync` never called | Not overridden, or the DLL is stale | Rebuild and restart the host |
| `FileNotFoundException: ApiGateway.Contracts` | `Private=false` not applied | Fix the `.csproj` |
| Startup aborts with your exception | `InitializeAsync` threw -- by design | Validate the message; catch it if the plugin is optional |
| Works locally, fails in Docker | Path case sensitivity or missing env vars | Check `PluginMetadata__...` names and `Plugins/` inside the image |
| Random `InvalidOperationException` on parallel requests | Shared mutable state without locking | Guard `static` state with `SemaphoreSlim` or `Interlocked` |

### Enable verbose plugin logs

```json
{
  "Logging": {
    "LogLevel": {
      "ApiGateway.Util.PluginService": "Debug"
    }
  }
}
```

`Debug` adds messages for plugins that do not require initialization and for missing
configuration sections.

---

## 15. Complete reference example

A plugin with configuration, validation, static state and response mutation:

```csharp
using System.Net.Http;
using ApiGateway.Contracts;

namespace MyCompany.Plugins;

/// <summary>
/// Adds a configurable header to the request and echoes it on the response.
/// </summary>
public sealed class RequestTagPlugin : DelegatingHandler, IPlugin
{
    // Static: shared across every handler instance Ocelot creates.
    private static string _headerName = "X-Request-Tag";
    private static string _tag = "gateway";
    private static bool _overwrite;

    public string Name => "Request Tag";
    public bool IsGlobal => true;

    public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
    {
        _headerName = metadata.GetOrDefault("HeaderName", _headerName);
        _tag = metadata.GetRequired("Tag")
            ?? throw new InvalidOperationException(
                $"'{metadata.PluginName}' requires 'PluginMetadata:{metadata.PluginName}:Tag'. " +
                $"Received keys: [{string.Join(", ", metadata.Keys)}]");
        _overwrite = metadata.GetBool("OverwriteExisting");

        return Task.CompletedTask;
    }

    public Task ShutdownAsync(CancellationToken cancellationToken)
    {
        // Nothing to release.
        return Task.CompletedTask;
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        if (_overwrite || !request.Headers.Contains(_headerName))
            request.Headers.TryAddWithoutValidation(_headerName, _tag);

        var response = await base.SendAsync(request, cancellationToken)
            .ConfigureAwait(false);

        response.Headers.TryAddWithoutValidation(
            "X-Request-Tag-Applied",
            $"{_headerName}={_tag}");

        return response;
    }
}
```

Configuration:

```json
{
  "PluginMetadata": {
    "Request Tag": {
      "HeaderName": "X-Request-Tag",
      "Tag": "production",
      "OverwriteExisting": "false"
    }
  }
}
```

## Appendix A: quick template

```csharp
using System.Net.Http;
using ApiGateway.Contracts;

namespace MyCompany.Plugins;

public sealed class MyPlugin : DelegatingHandler, IPlugin
{
    private static string _setting = "default";

    public string Name => "My Plugin";
    public bool IsGlobal => true;

    public Task InitializeAsync(PluginMetadata metadata, CancellationToken cancellationToken)
    {
        _setting = metadata.GetOrDefault("Setting", _setting);
        return Task.CompletedTask;
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        // before the downstream call
        var response = await base.SendAsync(request, cancellationToken)
            .ConfigureAwait(false);
        // after the downstream call
        return response;
    }
}
```

```xml
<!-- MyPlugin.csproj
     Contract source: https://www.nuget.org/packages/ocelot-admin-plugin/ -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="ocelot-admin-plugin" Version="1.0.0">
      <ExcludeAssets>runtime</ExcludeAssets>
      <Private>false</Private>
    </PackageReference>
  </ItemGroup>
</Project>
```

---

