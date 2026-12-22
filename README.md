# Incident and Asset Management APIs

A local IT service management project containing two FastAPI services:

- **Incident Management API** - records incidents and integrates with the Asset API.
- **Asset Management API** - maintains an IT asset register and exposes protected management endpoints.

The services support SQLite or MySQL, provide interactive dashboards and Swagger documentation, and include Postman collections and pytest test suites.

## Repository layout

```text
asset-service/
|-- Code/
|   `-- incident_management_api/
|       |-- app/
|       |-- postman/
|       |-- tests/
|       `-- README.md
`-- asset-service/
    |-- app/
    |-- postman/
    |-- tests/
    |-- run-integrated.ps1
    `-- README.md
```

## Features

### Incident Management API

- Create, list, retrieve, search, and filter incident records.
- Update incident lifecycle status.
- Link incidents to assets or employees.
- Retrieve linked asset data through the Asset API.
- Provide a local operations workbench.
- Store incidents in SQLite.
- Use Pydantic validation and FastAPI-generated Swagger documentation.

### Asset Management API

- Register and manage IT assets.
- Filter assets by status, device type, location, and employee.
- Track asset assignment and lifecycle status.
- Provide an asset operations dashboard.
- Protect asset and activity routes with `X-API-Key`.
- Support SQLite by default and MySQL through PyMySQL.
- Include synthetic fixture data and Postman collections.

## Quick start

The supplied PowerShell launcher starts both services and configures a shared API key.

```powershell
cd asset-service\asset-service
.\run-integrated.ps1
```

Open the local interfaces:

| Interface | URL |
|---|---|
| Incident workbench | http://localhost:8000/dashboard |
| Incident Swagger UI | http://localhost:8000/docs |
| Asset dashboard | http://localhost:8001/dashboard |
| Asset Swagger UI | http://localhost:8001/docs |
| Health checks | http://localhost:8000/ and http://localhost:8001/api/v1/health |

Keep the generated API key private. It is saved in the ignored `asset-service/asset-service/.env` file and is not intended to be committed.

## Setup

Create and configure a virtual environment inside `asset-service/asset-service`:

```powershell
cd asset-service\asset-service
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\run-integrated.ps1
```

The launcher reuses an existing API key and running services when possible. Stop the API processes with `Ctrl+C` before restarting or changing the environment.

## Configuration

The Incident API uses these environment variables:

| Variable | Purpose | Default |
|---|---|---|
| `ASSET_API_BASE_URL` | Asset API base URL | `http://127.0.0.1:8001` |
| `ASSET_API_PATH_TEMPLATE` | Single-asset lookup path | `/api/v1/assets/{asset_id}` |
| `ASSET_API_TIMEOUT_SECONDS` | Asset API request timeout | `5` |
| `ASSET_API_KEY` | Shared key sent to the Asset API | Not set |

The Asset API uses:

| Variable | Purpose | Default |
|---|---|---|
| `ASSET_API_KEY` | Required key for protected endpoints | Not set |
| `DATABASE_URL` | SQLite or MySQL connection string | `sqlite:///./asset.db` |

Example MySQL configuration:

```powershell
$env:DATABASE_URL = "mysql+pymysql://user:pass@localhost:3306/asset_db"
```

Do not expose the HTTP services or API key outside a trusted network. Use HTTPS or a VPN for remote access.

## Testing

Run the Asset API tests:

```powershell
cd asset-service\asset-service
.\venv\Scripts\python.exe -m pytest -q
```

Run the Incident API tests:

```powershell
cd asset-service\Code\incident_management_api
python -m pytest -q
```

## API documentation

- [Incident API README](./asset-service/Code/incident_management_api/README.md)
- [Incident API development guide](./asset-service/Code/incident_management_api/API_DEVELOPMENT_GUIDE.md)
- [Asset API README](./asset-service/asset-service/README.md)

## Security

- Protected Asset API routes require the `X-API-Key` header.
- The Incident API forwards the effective Asset API key as `X-API-Key`.
- Browser-entered keys are held in browser session storage and are not written to incident records.
- Never commit `.env` files or API keys.