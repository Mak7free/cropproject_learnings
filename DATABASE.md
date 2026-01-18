# Database Schema Reference

## Tables Overview

```
┌─────────────────┐     ┌─────────────────┐
│     states      │     │      crops      │
├─────────────────┤     ├─────────────────┤
│ id (PK)         │     │ id (PK)         │
│ name            │     │ name            │
└────────┬────────┘     └────────┬────────┘
         │                       │
         │ 1:N                   │ 1:N
         ▼                       ▼
┌─────────────────┐     ┌─────────────────────────┐
│    districts    │     │    crop_statistics      │
├─────────────────┤     ├─────────────────────────┤
│ id (PK)         │◄────│ district_id (FK)        │
│ state_id (FK)   │     │ crop_id (FK)            │
│ name            │     │ year                    │
└─────────────────┘     │ area_1000_ha            │
                        │ production_1000_tons    │
                        │ yield_kg_ha             │
                        └─────────────────────────┘
```

## Table Details

### states
| Column | Type         | Description        |
|--------|--------------|--------------------|
| id     | SERIAL (PK)  | Auto-increment ID  |
| name   | VARCHAR(255) | State name         |

### districts
| Column   | Type         | Description           |
|----------|--------------|-----------------------|
| id       | SERIAL (PK)  | Auto-increment ID     |
| state_id | INTEGER (FK) | References states(id) |
| name     | VARCHAR(255) | District name         |

### crops
| Column | Type         | Description      |
|--------|--------------|------------------|
| id     | SERIAL (PK)  | Auto-increment ID|
| name   | VARCHAR(255) | Crop name        |

### crop_statistics
| Column               | Type          | Description              |
|----------------------|---------------|--------------------------|
| id                   | SERIAL (PK)   | Auto-increment ID        |
| district_id          | INTEGER (FK)  | References districts(id) |
| crop_id              | INTEGER (FK)  | References crops(id)     |
| year                 | INTEGER       | Year of record           |
| area_1000_ha         | NUMERIC(10,2) | Area in 1000 hectares    |
| production_1000_tons | NUMERIC(10,2) | Production in 1000 tons  |
| yield_kg_ha          | NUMERIC(10,2) | Yield in kg per hectare  |

## Sample Queries

```sql
-- Count total records
SELECT COUNT(*) FROM crop_statistics;

-- View all states
SELECT * FROM states ORDER BY name;

-- Get average yield by crop
SELECT c.name, AVG(cs.yield_kg_ha) as avg_yield
FROM crop_statistics cs
JOIN crops c ON cs.crop_id = c.id
GROUP BY c.name
ORDER BY avg_yield DESC;
```
