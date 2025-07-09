# Upgrade guidance for agensgraph

There are two strategy for upgrade.   

1. Upgrade the binary with its cluster data.
2. Use the newer binary, restore the cluster data by dump file.

They also have pros and cons, So you can choose the strategy based on your envionment.

## Binary Upgrade

This is an minimal example for how to use `pg_upgrade`.

1. Set the old and new binary path. Normally, the path has subdirectory named **bin**
```
OLD_TARGET_DIR=$(pwd)/build_2_14
NEW_TARGET_DIR=$(pwd)/build_2_16
```

2. Set the relevant environment variable. In this example, two directories(**OLD_TARGET_DATADIR**, **NEW_TARGET_DATADIR**) will be the data cluster. 
```
OLD_TARGET_LIB=$OLD_TARGET_DIR/lib
OLD_TARGET_BIN=$OLD_TARGET_DIR/bin
OLD_TARGET_DATADIR=$(pwd)/old

NEW_TARGET_LIB=$NEW_TARGET_DIR/lib
NEW_TARGET_BIN=$NEW_TARGET_DIR/bin
NEW_TARGET_DATADIR=$(pwd)/new
```

3. (Optional) If you got an error related to the `.so` file, considerate this.
```
export LD_LIBRARY_PATH=$OLD_TARGET_LIB
```

4. Old server initdb
```
$OLD_TARGET_BIN/initdb -D $OLD_TARGET_DATADIR
```

5. Start the old server
```
$OLD_TARGET_BIN/ag_ctl -D $OLD_TARGET_DATADIR -l logfile start
```

6. New server initdb
```
$NEW_TARGET_BIN/initdb -D $NEW_TARGET_DATADIR
```

7. shutdown old server
```
$OLD_TARGET_BIN/pg_ctl -D $OLD_TARGET_DATADIR -l logfile stop
```

8. Check `pg_upgrade` with --check flag
```
$NEW_TARGET_BIN/pg_upgrade --check -b $OLD_TARGET_BIN -B $NEW_TARGET_BIN -d $OLD_TARGET_DATADIR -D $NEW_TARGET_DATADIR
```

9. Do `pg_upgrade`
```
$NEW_TARGET_BIN/pg_upgrade -b $OLD_TARGET_BIN -B $NEW_TARGET_BIN -d $OLD_TARGET_DATADIR -D $NEW_TARGET_DATADIR
```

10. Execute delete script
```
./delete_old_cluster.sh
```

11. Start new server
```
$NEW_TARGET_BIN/ag_ctl -D $NEW_TARGET_DATADIR -l logfile start
```

## Dump & Restore

This is an minimal example for how to use `pg_dump` and `pg_restore`.

1. Set the old and new binary path. Normally, the path has subdirectory named **bin**
```
OLD_TARGET_DIR=$(pwd)/build_2_14
NEW_TARGET_DIR=$(pwd)/build_2_16
```

2. Set the relevant environment variable. In this example, two directories(**OLD_TARGET_DATADIR**, **NEW_TARGET_DATADIR**) will be the data cluster. 
```
OLD_TARGET_LIB=$OLD_TARGET_DIR/lib
OLD_TARGET_BIN=$OLD_TARGET_DIR/bin
OLD_TARGET_DATADIR=$(pwd)/old

NEW_TARGET_LIB=$NEW_TARGET_DIR/lib
NEW_TARGET_BIN=$NEW_TARGET_DIR/bin
NEW_TARGET_DATADIR=$(pwd)/new
```

3. (Optional) If you got an error related to the `.so` file, considerate this.
```
export LD_LIBRARY_PATH=$OLD_TARGET_LIB
```

4. Old server initdb
```
$OLD_TARGET_BIN/initdb -D $OLD_TARGET_DATADIR
```

5. Start the old server
```
$OLD_TARGET_BIN/ag_ctl -D $OLD_TARGET_DATADIR -l logfile start
```

6. Run `pg_dump`
```
$OLD_TARGET_BIN/pg_dump -d postgres -F c -n my_graph -f old.dump
```

7. New server initdb
```
$NEW_TARGET_BIN/initdb -D $NEW_TARGET_DATADIR
```

8. Shutdown old server
```
$OLD_TARGET_BIN/pg_ctl -D $OLD_TARGET_DATADIR -l logfile stop
```

9. Start new server
```
$NEW_TARGET_BIN/ag_ctl -D $NEW_TARGET_DATADIR -l logfile start
```

10. Do `pg_resore`
```
$NEW_TARGET_BIN/pg_restore -d postgres -F c old.dump
```

# Caveat & Workaround
If you are using older build and face element creation issue ([Upgrade Issue#751](https://github.com/skaiworldwide-oss/agensgraph/issues/751))
Users can use following work around after upgrade (binary upgrade, dump & restore)

## For a single label
Change the `graph_name` and `label_name`.

`ALTER TABLE graph_name.label_name ALTER COLUMN properties SET DEFAULT jsonb_build_object();`

```SQL
postgres=# ALTER TABLE my_graph.old_vlabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
ALTER TABLE
```
## For all labels in the graph
Simply, change the `graph_name` to your graph.

```PLpgSQL
DO $$
DECLARE
    rec RECORD;
    alter_sql TEXT;
    select_sql TEXT;
    graph_name VARCHAR := 'my_graph';
BEGIN
    select_sql := '
            SELECT labname 
            FROM ag_label, ag_graph 
            WHERE ag_label.graphid = ag_graph.oid 
            AND ag_graph.graphname = '|| quote_literal(graph_name) ||';' ;
    FOR rec IN EXECUTE select_sql LOOP
        alter_sql := format('ALTER TABLE %I.%I ALTER COLUMN properties SET DEFAULT jsonb_build_object();', graph_name, rec.labname);
        RAISE NOTICE 'Executing: %', alter_sql;
        EXECUTE alter_sql;
    END LOOP;
END;
$$;
```

```SQL
NOTICE:  Executing: ALTER TABLE my_graph.ag_edge ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE my_graph.ag_vertex ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE my_graph.knows ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE my_graph.old_elabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE my_graph.old_vlabel ALTER COLUMN properties SET DEFAULT jsonb_build_object();
NOTICE:  Executing: ALTER TABLE my_graph.person ALTER COLUMN properties SET DEFAULT jsonb_build_object();
```

# See also

Some links might be helpful to your tasks...

https://www.postgresql.org/docs/current/pgupgrade.html   
https://www.postgresql.org/docs/current/app-pgdump.html   
https://www.postgresql.org/docs/current/app-pg-dumpall.html   
https://www.postgresql.org/docs/current/app-pgrestore.html   

