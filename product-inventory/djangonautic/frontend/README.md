# Product Management Frontend

React + TypeScript dashboard for the existing Django product API.

## Prerequisites

From the Django project root, run:

```powershell
python manage.py migrate
python manage.py seed_products
python manage.py runserver
```

The API is available at `http://127.0.0.1:8000/api/products/`.

## Install and run

From this `frontend/` directory:

```powershell
npm install
npm run dev
```

Vite proxies `/api` requests to `http://127.0.0.1:8000`. Keep Django running separately.

## Build and lint

```powershell
npm run build
npm run lint
```
