# Django Product Manager

A product management app with a Django JSON API and a React frontend. The frontend uses Axios to manage products, search the catalog, and filter by category.

## Requirements

- Python 3.12 or newer
- Node.js 20.19+ or 22.12+
- npm

## Run the Django API

Run these commands from the directory containing `manage.py`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
```

Optionally load the sample products:

```powershell
python manage.py seed_products
```

Start the backend:

```powershell
python manage.py runserver 127.0.0.1:8000
```

The API is available at `http://127.0.0.1:8000/api/`.

## Run the React frontend

Open a second terminal in the directory containing `manage.py`:

```powershell
Set-Location .\frontend
npm ci
Copy-Item .env.example .env
npm run dev
```

Open the Vite URL shown in the terminal (usually `http://localhost:5173/`). Keep both the Django server and Vite running while using the app.

Axios reads its API base URL from `VITE_API_BASE_URL`. The example file points to `http://127.0.0.1:8000/api`; the same URL is used if the variable is unset.

## CORS

Django allows these local React origins by default:

- `http://localhost:5173`
- `http://127.0.0.1:5173`

For another frontend origin, set `CORS_ALLOWED_ORIGINS` in the environment running Django to a comma-separated list of exact origins, including the scheme and port. Avoid wildcard origins, especially in production. Restart Django after changing the setting.

## Tests and checks

Run Django checks and tests:

```powershell
python manage.py check
python manage.py test products
```

Run frontend checks from `frontend`:

```powershell
npm run build
npm run lint
```

## API reference

See [API_ROUTES.md](API_ROUTES.md) for product endpoints, fields, request examples, and response formats.

## Production note

The included Django settings are for local development. Before deployment, configure a production secret key, disable debug mode, set allowed hosts, and restrict CORS to the deployed frontend origin.