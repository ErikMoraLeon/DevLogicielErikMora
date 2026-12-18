# Habitudes · 10 — Schéma de la base de données (SQL)

Erik Mora León · M1 Sciences cognitives · Développement logiciel

---

<a id="doc-029"></a>

# schema.sql

Fichier source · `10_Schema_SQL/schema.sql`

```sql
-- PostgreSQL · app/backend/repository.py · PostgresRepository.initialize
CREATE TABLE IF NOT EXISTS habit_profile_records (
    profile_id UUID PRIMARY KEY,
    records JSONB NOT NULL CHECK (jsonb_typeof(records) = 'object')
);
```
