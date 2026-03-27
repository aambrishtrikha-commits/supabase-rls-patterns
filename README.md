# Supabase RLS Patterns

Copy-paste Row Level Security patterns for Supabase PostgreSQL — multi-tenant isolation, role-based access, soft deletes, audit trails, and common gotchas.

## Why This Exists

RLS is Supabase's killer feature and biggest footgun. One wrong policy = data leaks across tenants. These patterns are extracted from production apps where getting RLS wrong means real business damage.

## Patterns

### 1. Basic Owner Isolation
Users can only access their own records.

```sql
-- Users see only their own rows
CREATE POLICY "Users own data" ON items
  FOR ALL USING (user_id = auth.uid());
```

### 2. Multi-Tenant (Organization/Branch)
Users see data belonging to their organization.

```sql
-- Step 1: Store org_id in user profile
-- Step 2: Policy checks org membership
CREATE POLICY "Tenant isolation" ON orders
  FOR ALL USING (
    org_id IN (
      SELECT org_id FROM org_members
      WHERE user_id = auth.uid()
    )
  );
```

### 3. Role-Based Access
Different permissions per role.

```sql
-- Admins: full access
CREATE POLICY "Admin full access" ON items
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM users
      WHERE id = auth.uid() AND role IN ('ADMIN', 'SUPERADMIN')
    )
  );

-- Agents: read own only
CREATE POLICY "Agent read own" ON items
  FOR SELECT USING (
    created_by = auth.uid() AND
    EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'AGENT')
  );
```

### 4. Soft Delete Protection
Hide soft-deleted records from normal queries.

```sql
CREATE POLICY "Hide deleted" ON items
  FOR SELECT USING (is_active = true);

-- Only admins can see deleted records
CREATE POLICY "Admin sees deleted" ON items
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'ADMIN')
  );
```

### 5. Service Key Bypass
Backend Worker (service key) gets full access.

```sql
CREATE POLICY "Service key full access" ON items
  FOR ALL USING (
    current_setting('request.jwt.claim.role', true) = 'service_role'
  );
```

### 6. Read-Only Public Data
Some data is public (no auth needed).

```sql
CREATE POLICY "Public read" ON products
  FOR SELECT USING (is_published = true);
```

### 7. Insert-Only (Audit Trail)
Users can insert but never update or delete.

```sql
CREATE POLICY "Insert only" ON audit_logs
  FOR INSERT WITH CHECK (user_id = auth.uid());
-- No SELECT/UPDATE/DELETE policies = no access to those operations
```

### 8. Time-Based Access
Records only accessible within a time window.

```sql
CREATE POLICY "Active only" ON promotions
  FOR SELECT USING (
    starts_at <= now() AND ends_at >= now()
  );
```

## Schema Patterns

### Standard Table Template
```sql
CREATE TABLE items (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  -- your columns here
  created_by UUID REFERENCES users(id),
  org_id UUID REFERENCES organizations(id),
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Auto-update trigger
CREATE TRIGGER items_updated_at
  BEFORE UPDATE ON items
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Indexes on FKs
CREATE INDEX idx_items_created_by ON items(created_by);
CREATE INDEX idx_items_org_id ON items(org_id);

-- Enable RLS
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
```

### update_updated_at Trigger Function
```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## Common Gotchas

| Gotcha | What Happens | Fix |
|--------|-------------|-----|
| RLS not enabled | All data exposed to all users | `ALTER TABLE x ENABLE ROW LEVEL SECURITY` on EVERY table |
| No policy = no access | Users get 0 rows (not all rows) | Always add at least one policy per table |
| Service key in frontend | Bypasses all RLS | NEVER expose service key to client-side code |
| `auth.uid()` returns null | Anonymous users match no policies | Handle anon access explicitly |
| OR in policies | Can accidentally widen access | Use separate policies instead of OR |
| Missing index on FK | RLS policies become slow at scale | Index every column used in policies |
| Forgot new table | New table has no RLS | Checklist: every CREATE TABLE → ENABLE RLS |

## Multi-App on One Supabase Project

For running multiple apps on one free-tier project:

```sql
-- Schema separation (safest)
CREATE SCHEMA app_one;
CREATE SCHEMA app_two;

-- Revoke cross-schema access
REVOKE ALL ON SCHEMA app_one FROM app_two_role;
REVOKE ALL ON SCHEMA app_two FROM app_one_role;
```

See [docs/MULTI_APP.md](docs/MULTI_APP.md) for full guide.

## Topics

`supabase` `postgresql` `rls` `row-level-security` `multi-tenant` `rbac` `database` `security` `authorization`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
