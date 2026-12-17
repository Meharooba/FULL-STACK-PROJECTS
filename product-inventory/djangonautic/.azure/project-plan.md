# Djangonautic Product Management Dashboard

**Status**: Approved
**Created**: 2026-12-17
**Mode**: Standard

## 1. Project Overview

Build a React + TypeScript product management dashboard in `frontend/` within the existing Django project. Use Axios to integrate with the existing Django product API. The app is for local development and is not an Azure deployment.

## 2. Requirements

- Display products in a searchable, responsive table/list with name, category, price, stock, and description details.
- Support creating, editing, and deleting products through the existing API.
- Provide clear loading, empty, success, validation, and request-error states.
- Keep the existing backend, product model, SQLite database, and API behavior; do not broaden backend scope.
- No sign-in flow is required for this local development dashboard.

## 3. Application Type

SPA + API: a React single-page frontend backed by the existing Django API.

## 4. Services

| Service | Type | Technology | Status | Responsibilities |
| --- | --- | --- | --- | --- |
| Product Management Dashboard | Frontend | React, TypeScript, Vite, Axios | New, under `frontend/` | Search and manage products through the API. |
| Django Products API | Backend | Existing Django project | Existing | Serve product list/detail and CRUD endpoints at `/api/products/`. |

The frontend must use the existing response envelopes (`{ "products": [...] }` for list and `{ "product": {...} }` for detail/create/update), send JSON for writes, and display API validation errors. Use the existing API's `PATCH` behavior for edits where practical; do not replace or migrate the backend.

## 5. Data Stores

| Data store | Use | Status |
| --- | --- | --- |
| SQLite | Existing Django persistence for products | Existing; no schema changes planned |

No additional datastore, file storage, queue, or cache is required.

## 6. Design System & UI

**Component Library**: Fluent UI v9
**Visual direction**: Clean, compact inventory-management dashboard with a neutral surface, clear hierarchy, and accessible contrast.
**Layout**: Responsive dashboard header with product count and an Add Product action; search field above a products table; row-level Edit and Delete actions; create/edit form in a dialog or focused panel; confirmation before deletion.
**Interaction states**: Loading indicator or skeleton, empty catalog and no-search-results messages, disabled submission while saving, inline field errors, API error feedback with retry where appropriate, and a success notification after mutations.
**Accessibility**: Semantic headings and form labels, keyboard-accessible dialogs and actions, visible focus states, and status/error announcements.
**Preview scope**: Dashboard with sample product rows, search, and a product create/edit form representation. Preview data is illustrative only; the running app must load live products from Django.

## 7. Implementation Plan

1. Create the Vite React + TypeScript application in `frontend/`.
2. Add Fluent UI v9 and Axios dependencies, typed product/API models, and a single API client module.
3. Configure the Vite development-server proxy so frontend `/api` requests forward to the local Django server at `http://127.0.0.1:8000`; keep the frontend API base relative to avoid requiring a Django CORS change for local development.
4. Implement product list/search and create, edit, and delete flows against the existing API, including validation and request states.
5. Add setup/run instructions for the frontend and document that Django must be running separately.

## 8. Validation

- Install frontend dependencies and run the production frontend build.
- Run the existing Django checks and product API tests without modifying backend behavior.
- Verify list, search, create, edit, and delete against the running Django API, including empty results and API validation/error responses.
- Confirm responsive layout, keyboard access, and form feedback at desktop and narrow viewport widths.
