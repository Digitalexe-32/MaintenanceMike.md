# API Documentation - Maintenance Mike

## Base URL
```
http://localhost:5000/api
```

## Endpoints

### Units Management

#### Get All Units
```http
GET /api/units
```
Returns all units in the system.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Pump A1",
    "type": "Pump",
    "location": "Building B",
    "serialNumber": "SN12345",
    "status": "active",
    "createdAt": "2026-05-16T10:30:00Z"
  }
]
```

#### Get Unit Details with Repair History
```http
GET /api/units/:id
```
Returns a specific unit with all its repair records.

**Response:**
```json
{
  "id": 1,
  "name": "Pump A1",
  "type": "Pump",
  "location": "Building B",
  "serialNumber": "SN12345",
  "status": "active",
  "repairs": [
    {
      "id": 1,
      "unitId": 1,
      "description": "Oil change",
      "date": "2026-05-15T14:20:00Z",
      "technician": "Mike",
      "cost": 50.00,
      "partsUsed": "Oil filter, synthetic oil",
      "notes": "Regular maintenance"
    }
  ]
}
```

#### Create a New Unit
```http
POST /api/units
Content-Type: application/json

{
  "name": "Pump A1",
  "type": "Pump",
  "location": "Building B",
  "serialNumber": "SN12345"
}
```

**Response:** `201 Created`

#### Update a Unit
```http
PUT /api/units/:id
Content-Type: application/json

{
  "name": "Pump A1",
  "type": "Pump",
  "location": "Building B",
  "serialNumber": "SN12345",
  "status": "maintenance"
}
```

#### Delete a Unit
```http
DELETE /api/units/:id
```

---

### Repairs Management

#### Get All Repairs
```http
GET /api/repairs
```
Returns all repair logs in the system.

#### Get Repairs for a Specific Unit
```http
GET /api/units/:unitId/repairs
```
Returns all repairs for a specific unit.

#### Create a Repair Log
```http
POST /api/repairs
Content-Type: application/json

{
  "unitId": 1,
  "description": "Oil change",
  "technician": "Mike",
  "cost": 50.00,
  "partsUsed": "Oil filter, synthetic oil",
  "notes": "Regular maintenance"
}
```

**Response:** `201 Created`

#### Update a Repair Log
```http
PUT /api/repairs/:id
Content-Type: application/json

{
  "description": "Oil change and filter replacement",
  "technician": "Mike",
  "cost": 65.00,
  "partsUsed": "Oil filter, synthetic oil",
  "notes": "Updated maintenance record"
}
```

#### Delete a Repair Log
```http
DELETE /api/repairs/:id
```

---

## Health Check

#### Check Server Status
```http
GET /api/health
```

**Response:**
```json
{
  "status": "OK",
  "timestamp": "2026-05-16T10:30:00Z"
}
```

---

## Status Codes

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid input
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

---

## Example Usage with curl

### Add a new unit:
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

### Log a repair:
```bash
curl -X POST http://localhost:5000/api/repairs \
  -H "Content-Type: application/json" \
  -d '{
    "unitId": 1,
    "description": "Oil change",
    "technician": "Mike",
    "cost": 50.00,
    "partsUsed": "Oil filter, synthetic oil",
    "notes": "Regular maintenance"
  }'
```

### Get all repairs for a unit:
```bash
curl http://localhost:5000/api/units/1/repairs
```

---

Made with ❤️ for maintenance professionals
