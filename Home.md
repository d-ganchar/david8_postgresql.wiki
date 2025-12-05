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

### etc

[Row-level locking](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_select_with_lock.py)