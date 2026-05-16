# Setup Instructions

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Git

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/Digitalexe-32/MaintenanceMike.md.git
cd MaintenanceMike.md
```

### 2. Install Dependencies

```bash
npm install
```

This will install:
- **express** - Web framework
- **cors** - Cross-origin resource sharing
- **sqlite3** - Database
- **dotenv** - Environment variables
- **nodemon** - Development server auto-reload

### 3. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` if needed (optional - defaults work for local development):

```
PORT=5000
NODE_ENV=development
DATABASE_PATH=./data/maintenance.db
```

### 4. Start the Server

For development (with auto-reload):

```bash
npm run dev
```

For production:

```bash
npm start
```

### 5. Verify Installation

Once the server is running, test it:

```bash
curl http://localhost:5000/api/health
```

You should get:

```json
{
  "status": "OK",
  "timestamp": "2026-05-16T10:30:00Z"
}
```

## Using the API

### 1. Create a Unit

```bash
curl -X POST http://localhost:5000/api/units \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Pump A1",
    "type": "Pump",
    "location": "Building B",
    "serialNumber": "SN12345"
  }'
```

Response (note the `id`):

```json
{
  "id": 1,
  "name": "Pump A1",
  "type": "Pump",
  "location": "Building B",
  "serialNumber": "SN12345",
  "status": "active",
  "createdAt": "2026-05-16T10:30:00Z",
  "updatedAt": "2026-05-16T10:30:00Z"
}
```

### 2. Log a Repair

```bash
curl -X POST http://localhost:5000/api/repairs \
  -H "Content-Type: application/json" \
  -d '{
    "unitId": 1,
    "description": "Oil change and filter replacement",
    "technician": "Mike Johnson",
    "cost": 65.50,
    "partsUsed": "Oil filter, synthetic oil 5L",
    "notes": "Regular maintenance - unit running smoothly"
  }'
```

### 3. View Unit with Repair History

```bash
curl http://localhost:5000/api/units/1
```

Response:

```json
{
  "id": 1,
  "name": "Pump A1",
  "type": "Pump",
  "location": "Building B",
  "serialNumber": "SN12345",
  "status": "active",
  "createdAt": "2026-05-16T10:30:00Z",
  "updatedAt": "2026-05-16T10:30:00Z",
  "repairs": [
    {
      "id": 1,
      "unitId": 1,
      "description": "Oil change and filter replacement",
      "date": "2026-05-16T10:35:00Z",
      "technician": "Mike Johnson",
      "cost": 65.50,
      "partsUsed": "Oil filter, synthetic oil 5L",
      "notes": "Regular maintenance - unit running smoothly",
      "createdAt": "2026-05-16T10:35:00Z",
      "updatedAt": "2026-05-16T10:35:00Z"
    }
  ]
}
```

## Database

The SQLite database is automatically created in:

```
data/maintenance.db
```

Database schema includes:

- **units** table - Stores all equipment/units
- **repairs** table - Stores all maintenance records

Foreign key constraints ensure data integrity.

## Troubleshooting

### Port Already in Use

If port 5000 is already in use, change it in `.env`:

```
PORT=3000
```

Then run: `npm run dev`

### Database Permission Error

Make sure the `data/` directory exists and is writable:

```bash
mkdir -p data
chmod 755 data
```

### Module Not Found

Reinstall dependencies:

```bash
rm -rf node_modules package-lock.json
npm install
```

## Project Structure

```
MaintenanceMike.md/
├── server/
│   ├── index.js              # Main Express server
│   ├── database/
│   │   └── db.js            # SQLite database setup & queries
│   └── routes/
│       ├── units.js         # Unit management endpoints
│       └── repairs.js       # Repair logging endpoints
├── data/                    # Database files (auto-created)
├── package.json             # Dependencies
├── .env.example            # Environment template
├── .gitignore              # Git ignore rules
├── README.md               # Project overview
├── SETUP.md               # This file
└── API_DOCUMENTATION.md   # Full API reference
```

## Next Steps

1. Review `API_DOCUMENTATION.md` for all available endpoints
2. Create units for all your equipment
3. Log maintenance and repair work
4. Monitor your maintenance history

---

Need help? Check the API documentation or review the code comments for more details!
