# Premium Stays

**Premium Stays** is a travel and accommodation website where visitors can browse hotels, resorts, villas, apartments and ready-made tour packages, open the details of any item, and book a stay or a trip. An admin page lets the team add, edit and delete items. Everything shown on the site comes from a Node.js / Express / MongoDB back-end, so the data stays saved after the server restarts.

Course: Web Programming, Fall 2026 – Faculty of Computers and Data Science, Alexandria University (Phase 2 – Back-end).

## Team members

| # | Full name | Student ID | Main contribution |
|---|-----------|-----------|-------------------|
| 1 |ريهام محمد ابراهيم| 2402241878 | MongoDB connection (Mongoose) and the main `Trip` model with validations |
| 2 | دنيا محمد عبد العزيز  | 2402246091 | `Booking` model (second collection) and `seed.js` with 12 realistic trips + 10 bookings |
| 3 |إسراء محمود سليمان أحمد | 2403242767 | `GET /api/items` (with filters), `GET /api/items/:id`, `POST /api/items` and error handling |
| 4 | آية ابراهيم السيد ابراهيم | 2403243202 | `PUT /api/items/:id`, `DELETE /api/items/:id`, ID validation and error handling |
| 5 |سلمى خالد السيد موسى | 2403245399 | Landing, Listing and Details pages connected to the API with `fetch()` |
| 6 | جنى رضا محمد | 2403246321 | Manage page: list, add, edit and delete items through the API |
| 7 | سلمى محمد كامل محمود | 2403245050 | Second collection routes (`/api/bookings`), booking form + bookings page, `package.json` scripts, README, final repository check |

> 

## Tech stack

**Front-end:** HTML5, CSS3, vanilla JavaScript (`fetch()`), Google Fonts, light / dark theme.

**Back-end:** Node.js, Express 4, MongoDB, Mongoose 8, dotenv, nodemon (development).

## Project structure

```
backend/
  server.js        Express app and all API routes
  db.js            MongoDB connection
  models/          Trip.js (main collection), Booking.js (second collection)
  data.js          Seed data (12 trips, 10 bookings)
  seed.js          Fills the database
  .env.example     Example environment variables
frontend/          Phase 1 pages (HTML, CSS, JS) now connected to the API
```

## How to run

1. Install **Node.js 18+** and **MongoDB** (local Community Server, or a free MongoDB Atlas cluster).
2. Create the environment file:
   ```bash
   cd backend
   cp .env.example .env      # on Windows: copy .env.example .env
   ```
   | Variable | Description | Example |
   |----------|-------------|---------|
   | `PORT` | Port of the server | `3000` |
   | `MONGO_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/premium_stays` |
3. Install, seed and start:
   ```bash
   npm install
   npm run seed
   npm run dev
   ```
4. Open **http://localhost:3000** – the server also serves the `frontend/` folder. The API is at `http://localhost:3000/api`.

`npm start` runs the server without nodemon. The front-end pages call the API at `http://localhost:3000`, so keep the back-end on port 3000 (or update `API_URL` in the front-end scripts).

## API routes

### Main collection – items (trips, hotels, resorts, villas, apartments, tours)

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/items` | Get all items. Filters: `?category=` (Hotel, Resort, Apartment, Villa, Tour), `?destination=`, `?tripType=`, `?featured=true`, `?available=true`, `?minPrice=`, `?maxPrice=`, `?search=`, `?sort=` (`price`, `-price`, `rating`, `-rating`, `newest`) |
| GET | `/api/items/:id` | Get one item |
| POST | `/api/items` | Add a new item |
| PUT | `/api/items/:id` | Edit an item |
| DELETE | `/api/items/:id` | Delete an item |

### Second collection – bookings (created by the visitor)

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/bookings` | Get all bookings (newest first). Filters: `?status=` (pending, confirmed, cancelled), `?email=`, `?trip=<itemId>` |
| POST | `/api/bookings` | Create a booking. The booking reference and the status are set by the server |

### Errors

| Status | When |
|--------|------|
| 400 | Missing / invalid data, wrong ID format, invalid filter value |
| 404 | Item or trip not found, unknown API route |
| 500 | Unexpected server error |

## Pages

| Page | File | Data from the API |
|------|------|-------------------|
| Landing | `index.html` | Featured cards |
| Trips (listing + details) | `trips.html`, `trip-details.html` | Tours |
| Hotels (listing + details) | `hotels.html`, `hotel-details.html` | Hotels, resorts, villas, apartments |
| Booking form | `booking.html` | Reads the item, saves a booking (`POST /api/bookings`) |
| Bookings | `bookings.html` | All bookings (`GET /api/bookings`) |
| Manage | `manage.html` | Add, edit and delete items |

