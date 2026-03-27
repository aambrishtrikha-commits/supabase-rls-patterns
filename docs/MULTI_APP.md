# Running Multiple Apps on One Supabase Project

## Strategy: Schema Separation

Safest approach — structural isolation at the Postgres engine level.

```sql
-- Create schemas
CREATE SCHEMA app_one;
CREATE SCHEMA app_two;

-- Create roles
CREATE ROLE app_one_role;
CREATE ROLE app_two_role;

-- Grant schema access
GRANT USAGE ON SCHEMA app_one TO app_one_role;
GRANT ALL ON ALL TABLES IN SCHEMA app_one TO app_one_role;

-- Revoke cross-access
REVOKE ALL ON SCHEMA app_two FROM app_one_role;
REVOKE ALL ON SCHEMA app_one FROM app_two_role;
```

## Shared Auth
Both apps share `auth.users` but have separate profile tables:

```sql
CREATE TABLE app_one.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  app_id TEXT NOT NULL DEFAULT 'app_one'
);

CREATE TABLE app_two.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  app_id TEXT NOT NULL DEFAULT 'app_two'
);
```

## Key Discipline
Always create tables in the correct schema. Default is `public` — lazy mistakes here = data leak.
