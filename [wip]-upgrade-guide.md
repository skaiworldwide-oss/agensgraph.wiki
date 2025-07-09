# Upgrade guide for agensgraph





# Workaround

For the user who cannot use the new builds.

This workaround make user can use `pg_upgrade` or `pg_dump` & `pg_restore` without new binary.

## For a single label
Change the `graph_name` and `label_name`.

`ALTER TABLE graph_name.label_name ALTER COLUMN properties SET DEFAULT jsonb_build_object();`

```sql
postgres=# ALTER TABLE sp.old_vlabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
ALTER TABLE
```
## For all labels in the graph
Change the graph_name. `graph_name`.

```
DO $$
DECLARE
    rec RECORD;
    sql TEXT;
    graph_name VARCHAR := 'sp';
BEGIN
    FOR rec IN SELECT labname FROM ag_label LOOP
        sql := format('ALTER TABLE %I.%I ALTER COLUMN properties SET DEFAULT jsonb_build_object();', graph_name, rec.labname);
        RAISE NOTICE 'Executing: %', sql;
        EXECUTE sql;
    END LOOP;
END;
$$;
```
