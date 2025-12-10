To install:

```bash
$ pip install david8-postgresql
```

To init PostgreSQL query builder:

```python
from david8_postgresql import get_qb

qb = get_qb()
```

**Implementations:**

### String functions
[functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_str.py) module implements functions for string manipulation (or string operations). `concat()` example:

```python
from david8.expressions import val
from david8_postgresql.functions_str import concat

query = (
    qb
    .select(
        concat(
            'col1',
            1,
            'col2',
            0.5,
            val('static_value')
        ).as_('alias')
    )
    .from_table('table_name')
)

print(query.get_sql())
# SELECT concat(col1 || '1' || col2 || '0.5' || 'static_value') AS alias FROM table_name
```

For other examples see [test_functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_str.py)

### JSON Functions

[functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_json.py#L79) module implements functions for `json` processing. example:

```python
from david8_postgresql import get_qb
from david8.predicates import eq_e
from david8.expressions import param
from david8.functions import cast
from david8.cast_types import integer
from david8_postgresql.functions_json import del_key, extract_field, has_key, jsonb_set

(
    get_qb()
    .update()
    .table('events')
    .set_('meta', jsonb_set('meta', ['version'], {'name': 'Xia', 'major': 22}))
    .where(has_key('meta', 'version'))
).get_sql()
# [INFO]: UPDATE events SET meta = (jsonb_set(meta, '{version}', '{"name": "Xia", "major": 22}')) WHERE meta?'version'

(
    get_qb()
    .update()
    .table('events')
    .set_('meta', del_key('meta', 'version'))
    .where(eq_e(
        cast(extract_field('meta', 'version', 'major'), integer),
        param(0))
    )
).get_sql()
# [INFO]: UPDATE events SET meta = (meta-'version') WHERE CAST(meta->'version'->'major' AS INTEGER) = %(p1)s
# {'p1': 0}
```

see [test_functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_json.py)


### etc

- [Row-level locking](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_select_with_lock.py)
- [Issues](https://github.com/d-ganchar/david8_postgresql/issues) / [Milestones](https://github.com/d-ganchar/david8_postgresql/milestones)