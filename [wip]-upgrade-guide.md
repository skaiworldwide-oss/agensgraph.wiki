# Upgrade guide for agensgraph





# Workaround

For the user who cannot use the new builds.

This workaround make user can use `pg_upgrade` or `pg_dump` & `pg_restore` without new binary.

## For a single label
Change the `graph_name` and `label_name`.

`ALTER TABLE graph_name.label_name ALTER COLUMN properties SET DEFAULT jsonb_build_object();`

```SQL
postgres=# ALTER TABLE sp.old_vlabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
ALTER TABLE
```
## For all labels in the graph
Change the `graph_name`.

```PLpgSQL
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

```SQL
NOTICE:  Executing: ALTER TABLE sp.ag_edge ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE sp.ag_vertex ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE sp.knows ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE sp.old_elabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE sp.old_vlabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE sp.person ALTER COLUMN properties SET DEFAULT jsonb_build_object();
```

