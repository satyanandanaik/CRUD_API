# CRUD_API

An ASP.NET Core Web API starter on .NET 10 with OpenAPI and Docker support.

This is the starting point for a CRUD API. It currently exposes the sample weather forecast endpoint and is set up to run locally or in a Linux container.

## Tech stack

- .NET 10 / ASP.NET Core Web API (controllers)
- OpenAPI document via `Microsoft.AspNetCore.OpenApi`
- Multi-stage Dockerfile (Linux container)

## Project structure

```
CRUD_API.slnx
CRUD_API.csproj
Program.cs                 # Service registration and request pipeline
Controllers/
  WeatherForecastController.cs
WeatherForecast.cs         # Response model
CRUD_API.http              # Sample request for the VS / VS Code HTTP client
Dockerfile
```

## Endpoints

| Method | URL | Description |
| --- | --- | --- |
| GET | `/weatherforecast` | Returns five sample forecasts |
| GET | `/openapi/v1.json` | OpenAPI document (Development only) |

## Run locally

Prerequisite: the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```bash
git clone https://github.com/satyanandanaik/CRUD_API.git
cd CRUD_API
dotnet run
```

Then call the API:

```bash
curl http://localhost:5223/weatherforecast
```

## Run with Docker

```bash
docker build -t crud-api .
docker run --rm -p 8080:8080 crud-api
```

Then call the API:

```bash
curl http://localhost:8080/weatherforecast
```
