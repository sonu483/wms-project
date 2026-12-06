# Warehouse Management System Frontend

React frontend for a Warehouse Management System with role-based dashboards, product catalog, checkout, inventory tracking, order tracking, stock movements, profile/settings, and SMS/WhatsApp order confirmation support.

## Completed Modules

- Authentication: email/password login with server sessions, register with OTP, password reset, and role selection. Google sign-in is disabled until it can be verified by the backend.
- Roles: Admin, Manager, Operator, and User permissions.
- Dashboard: product/order/inventory summary, reports, notifications, low-stock alerts, and recent order widgets.
- Products: add, edit, delete, catalog seeding, image upload, category filtering, cart, product details, and checkout.
- Orders: staff order management, user order tracking, cancel/return/exchange requests, help requests, feedback, and manager approval/rejection.
- Inventory: warehouse-wise stock, low-stock alerts, search, add/edit/delete, and live refresh.
- Stock movement: incoming, outgoing, and transfer entry pages.
- Users: admin user listing and delete access.
- Notifications: order confirmation payload from frontend plus optional Twilio SMS/WhatsApp notification server.
- Settings/Profile: local profile preferences, theme, language, and profile details.

## Requirements

- Node.js 18 or newer
- npm
- Backend API running on port `8080` by default
- Optional notification server running on port `8081`

## Environment Setup

Copy `.env.example` to `.env` and change values when deploying:

```env
REACT_APP_API_BASE_URL=http://localhost:8080/api
REACT_APP_NOTIFICATION_API_URL=http://localhost:8081/api/notifications
```

`REACT_APP_API_BASE_URL` controls all main backend calls. `REACT_APP_NOTIFICATION_API_URL` controls the fallback notification API.

The backend accepts credentialed session requests from the configured local frontend origins. Keep database and mail credentials in backend environment variables (`WMS_DB_PASSWORD`, `WMS_MAIL_USERNAME`, and `WMS_MAIL_PASSWORD`) or in the backend's ignored `application-local.properties` file; do not commit credentials.

## Run Frontend

```powershell
npm install
npm start
```

Open `http://localhost:3000`.

## Run Notification Server

```powershell
Copy-Item notification-server\.env.example notification-server\.env
npm run notifications
```

By default the notification server uses `DRY_RUN=true`, so SMS/WhatsApp messages are logged without sending real messages. Add Twilio credentials in `notification-server/.env` and set `DRY_RUN=false` for real delivery.

## Verify

```powershell
npm test -- --watchAll=false
npm run build
```

## Demo Login

- Admin: `admin@wms.com` / `admin@8757`
- Manager: `manager@wms.com` / `manager@8757`
- Operator: `operator@wms.com` / `operator@8757`

Regular users can register from the login page.

## Backend Endpoints Used

- `POST /api/auth/login`
- `POST /api/auth/register/send-otp`
- `POST /api/auth/register/verify-otp`
- `POST /api/auth/password-reset`
- `/api/products`
- `/api/orders`
- `/api/inventory`
- `/api/users`
- `/api/warehouses`
- `/api/stock-movements`
- `/api/notifications/order-confirmation`

## Final Submission Checklist

- Start backend on `8080`.
- Start notification server on `8081` if SMS/WhatsApp demo is needed.
- Run frontend on `3000`.
- Test login/register, products, checkout, orders, inventory, and stock movement flows.
- Run `npm run build`.
- Initialize Git and commit the project before submission.
