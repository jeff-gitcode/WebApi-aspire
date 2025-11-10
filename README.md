# WebApi with OpenTelemetry and Aspire Dashboard

A .NET 9.0 Web API project demonstrating observability with OpenTelemetry instrumentation and the Aspire Dashboard for telemetry visualization.

## Demo
<video src="./doc/aspire-demo.mp4"></video>

## 🚀 Features

- **ASP.NET Core 9.0** Web API with minimal APIs
- **OpenTelemetry** integration for distributed tracing, metrics, and logging
- **Aspire Dashboard** for telemetry visualization
- **Docker Compose** setup for easy dashboard deployment
- **Weather Forecast API** with sample endpoints
- **HTTP client** for API testing

## 📋 Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/get-started) (for Aspire Dashboard)
- [Visual Studio Code](https://code.visualstudio.com/) or [Visual Studio 2022](https://visualstudio.microsoft.com/)

## 🛠️ Project Structure

```
WebApi/
├── Program.cs                          # Main application entry point
├── WebApi.csproj                       # Project file with dependencies
├── appsettings.json                    # Base configuration
├── appsettings.Development.json        # Development configuration with OTLP settings
├── docker-compose.yml                 # Aspire Dashboard container setup
├── WebApi.http                         # HTTP client requests for testing
├── Properties/
│   └── launchSettings.json            # Launch profiles
└── .gitignore                         # Git ignore rules
```

## 🔧 Installation & Setup

### 1. Clone and Restore Dependencies

```bash
# Navigate to the project directory
cd WebApi

# Restore NuGet packages
dotnet restore

# Build the project
dotnet build
```

### 2. Start the Aspire Dashboard

```bash
# Start the dashboard using Docker Compose
docker-compose up -d

# Verify the dashboard is running
docker-compose ps
```

The Aspire Dashboard will be available at: **http://localhost:18888**

### 3. Run the Web API

```bash
# Start the API in development mode
dotnet run
```

The API will be available at:
- HTTP: **http://localhost:5151**
- HTTPS: **https://localhost:7281**

## 📡 OpenTelemetry Configuration

The project includes comprehensive OpenTelemetry instrumentation:

### Tracing
- **ASP.NET Core** - HTTP request tracing
- **HTTP Client** - Outbound HTTP call tracing

### Metrics
- **Runtime Instrumentation** - .NET runtime metrics
- **ASP.NET Core Hosting** - Request metrics
- **Kestrel Server** - Server metrics
- **HTTP Client** - HTTP request metrics

### Logging
- **Structured Logging** - With scopes and formatted messages
- **OTLP Export** - Logs exported to Aspire Dashboard

### Configuration

OpenTelemetry is configured in [Program.cs](Program.cs):

```csharp
builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics =>
    {
        metrics.AddRuntimeInstrumentation()
            .AddMeter("Microsoft.AspNetCore.Hosting", "Microsoft.AspNetCore.Server.Kestrel", "System.Net.Http");
    })
    .WithTracing(tracing =>
    {
        tracing.AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation();
    });
```

OTLP endpoint configuration in [appsettings.Development.json](appsettings.Development.json):

```json
{
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317",
  "OTEL_SERVICE_NAME": "webapi-service",
  "OTEL_EXPORTER_PROTOCOL": "grpc"
}
```

## 🌐 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Returns "Hello world" |
| `/weatherforecast` | GET | Returns weather forecast data |
| `/openapi/v1.json` | GET | OpenAPI specification (Development only) |

## 🧪 Testing the API

Use the [WebApi.http](WebApi.http) file in Visual Studio Code to test the endpoints:

```http
### Get Weather Forecast
GET http://localhost:5151/weatherforecast
Accept: application/json

### Get Hello World
GET http://localhost:5151/
Accept: text/plain
```

Or use curl:

```bash
# Test the weather endpoint
curl http://localhost:5151/weatherforecast

# Test the root endpoint
curl http://localhost:5151/
```

## 📊 Observability Dashboard

### Accessing the Aspire Dashboard

1. Open **http://localhost:18888** in your browser
2. Navigate through the different sections:
   - **Traces**: View request traces and spans
   - **Metrics**: Monitor performance metrics
   - **Logs**: Review application logs

### Generating Telemetry Data

To see rich telemetry data:

1. Make multiple API requests using the HTTP file
2. Refresh the Aspire Dashboard to see:
   - HTTP request traces
   - Response times and status codes
   - Runtime metrics (GC, memory usage)
   - Application logs

## 🐳 Docker Configuration

The [docker-compose.yml](docker-compose.yml) file sets up the Aspire Dashboard:

```yaml
services:
  aspire-dashboard:
    image: mcr.microsoft.com/dotnet/nightly/aspire-dashboard:8.0.0-preview.6
    container_name: aspire-dashboard
    ports:
      - "18888:18888"  # Dashboard UI
      - "4317:18889"   # OTLP gRPC endpoint
    environment:
      - DOTNET_DASHBOARD_UNSECURED_ALLOW_ANONYMOUS=true
```

### Docker Commands

```bash
# Start the dashboard
docker-compose up -d

# View logs
docker-compose logs -f aspire-dashboard

# Stop the dashboard
docker-compose down

# Rebuild and start
docker-compose up -d --build
```

## 📦 Dependencies

Key NuGet packages used:

| Package | Version | Purpose |
|---------|---------|---------|
| Microsoft.AspNetCore.OpenApi | 9.0.8 | OpenAPI/Swagger support |
| OpenTelemetry.Exporter.OpenTelemetryProtocol | 1.13.0 | OTLP exporter |
| OpenTelemetry.Extensions.Hosting | 1.13.0 | Hosting integration |
| OpenTelemetry.Instrumentation.AspNetCore | 1.13.0 | ASP.NET Core tracing |
| OpenTelemetry.Instrumentation.Http | 1.13.0 | HTTP client tracing |
| OpenTelemetry.Instrumentation.Runtime | 1.13.0 | Runtime metrics |

## 🔍 Development

### Building the Project

```bash
# Clean and rebuild
dotnet clean
dotnet build

# Run with hot reload
dotnet watch run
```

### Configuration

- **Development**: Uses [appsettings.Development.json](appsettings.Development.json)
- **Production**: Uses [appsettings.json](appsettings.json)

### Launch Profiles

Configured in [Properties/launchSettings.json](Properties/launchSettings.json):

- **http**: HTTP only (port 5151)
- **https**: HTTPS + HTTP (ports 7281, 5151)

## 🚨 Troubleshooting

### Common Issues

1. **Dashboard not accessible**
   ```bash
   # Check if container is running
   docker ps
   
   # Restart the dashboard
   docker-compose restart
   ```

2. **No telemetry data**
   - Verify OTLP endpoint is correct in appsettings
   - Check that the dashboard container is running on port 4317
   - Ensure API requests are being made

3. **Build errors**
   ```bash
   # Clear NuGet cache
   dotnet nuget locals all --clear
   
   # Restore packages
   dotnet restore --force
   ```

## 📝 License

This project is for demonstration purposes. Modify as needed for your use case.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Happy coding!** 🎉

For questions or issues, please check the troubleshooting section or create an issue in the repository.