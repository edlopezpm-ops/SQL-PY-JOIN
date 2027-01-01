<!-- (kommiBo) Source-reviewed SQL learning recipe; synthetic examples only. -->
# Keep optional children optional when filtering ACTIVE

Put an optional child condition in ON when empty parents must remain visible. A WHERE condition on the child rejects the NULL-extended rows after the join.

Source: [SP_CreateTables.sql, line 23](../../SP_CreateTables.sql#L23). The source stores a nine-row JOIN glossary and defines a parent/child relation; it does not execute these JOIN exercises.

Run from the repository root:

    python docs/examples/outer-join-filter-placement.py

The [complete example](../examples/outer-join-filter-placement.py) uses the shared [in-memory synthetic fixture](../examples/_fixture.py). Every invocation creates a fresh database, enables foreign keys and closes it. No persistent database or historical user data is used.

Expected result: ON retains (9, None); WHERE returns only (7, 1) and (8, 3).

Dialect: The runnable example uses SQLite, not SQL Server. The relation or query shape is educational; SQL Server execution requires the separate disposable validator.

Limit: The source seeds ACTIVE=Y in every glossary row. The synthetic fixture includes an N child to expose filtering; it does not imply that an ACTIVE check constraint exists.

## Compare an empty parent with one that has only inactive children

Parent 9 starts with no children. Give parent 47 a single inactive child
and compare two ways to retain parents. Run `python -B` from the repository
root and paste this block.

```python
import sys
from contextlib import closing
sys.path.insert(0, "docs/examples")
from _fixture import connect

# (kommiBo) Count matching children for the two edge cases in one fixture.
query = """SELECT p.INTERNAL_NUM, COUNT(j.INTERNAL_REG_NUM)
           FROM REGISTER p LEFT JOIN REGISTER_JOIN j ON j.INTERNAL_NUM = p.INTERNAL_NUM
           {condition}
           GROUP BY p.INTERNAL_NUM ORDER BY p.INTERNAL_NUM"""
with closing(connect()) as db:
    db.execute("INSERT INTO REGISTER VALUES (47, 'InactiveOnly', 'Y')")
    db.execute("""INSERT INTO REGISTER_JOIN
                  (INTERNAL_NUM, JOIN_NAME, JOIN_DIRECTION, ACTIVE, DATE_TIME_STAMP)
                  VALUES (47, 'JOIN', 'matching', 'N', '2026-01-01T12:00:00')""")
    on_rows = db.execute(query.format(condition="AND j.ACTIVE = 'Y'")).fetchall()
    fallback = "WHERE j.ACTIVE = 'Y' OR j.INTERNAL_REG_NUM IS NULL"
    where_rows = db.execute(query.format(condition=fallback)).fetchall()
    assert on_rows == [(7, 1), (8, 1), (9, 0), (47, 0)]
    assert where_rows == [(7, 1), (8, 1), (9, 0)]
    print(on_rows, where_rows)
```

The unfiltered join finds a real child for 47, so it creates no NULL
placeholder. The `WHERE` clause then removes that child and the parent
disappears. Filtering in `ON` leaves both parents visible with zero matches.
The two SQL fragments above are fixed literals. Bind any user-supplied values
as shown in [the parameter recipe](parameterized-values.md).

Review evidence should name the source SHA, interpreter/SQLite version, input, query, observed rows and unexecuted scope. Use the [source and validation map](README.md) to distinguish these examples from SQL Server tests.
