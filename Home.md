### Install

```bash
$ pip install david8-postgresql
```

### Query example

```python
from david8.predicates import ne, ne_c
from david8.expressions import col
from david8.joins import left
from david8.functions import count
from david8_postgresql import get_qb
from david8_postgresql.functions_json import extract_field

qb = get_qb()
query = (
    qb.with_(
        (
            'events',
            qb.select(
                'system_name',
                extract_field('provider_id', 'id').as_('provider_id'),
                'day'
            )
            .from_table('legacy_events')
            .where(ne('version', 'v1'))
            .union(
                qb
                .select('name', 'provider_id', 'day')
                .from_table('events_v2')
                .where(ne_c('name', 'full_name'))
            )
        )
    )
    .select(
        col('n.real_name').as_('name'),
        col('e.provider_id').as_('provider_id'),
        col('e.day').as_('day'),
        count('*').as_('events_count')
    )
    .from_table('events', 'e')
    .join(left().table('event_names').as_('n').using('system_name'))
    .group_by('n.real_name', 'e.day', 'e.provider_id')
    .order_by_desc('e.day')
)

print(query.get_sql())
# WITH events AS (
#     SELECT system_name,
#            provider_id->'id' AS provider_id,
#            day
#       FROM legacy_events
#      WHERE version != %(p1)s
#      UNION ALL
#     SELECT name,
#            provider_id,
#            day
#       FROM events_v2
#      WHERE name != full_name
# )
# SELECT n.real_name AS name,
#        e.provider_id AS provider_id,
#        e.day AS day,
#        count(*) AS events_count
#   FROM events AS e
#   LEFT JOIN event_names AS n USING (system_name)
#  GROUP BY n.real_name, e.day, e.provider_id
#  ORDER BY e.day DESC

print(query.get_parameters())  # {'p1': 'v1'}
```

### Functions

| Description   |      Examples / Tests      |  module |
|----------|:-------------:|------:|
| `strings` processing |  [test_functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_str.py) | [functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_str.py) |
| `json` processing |  [test_functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_json.py) | [functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_json.py#L79) |
| `array` processing |  [test_functions_array.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_array.py) | [functions_array.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_array.py) |

### Links

- [Row-level locking](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_select_with_lock.py) tests
- [Update](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_update.py) tests
- [Issues](https://github.com/d-ganchar/david8_postgresql/issues) / [Milestones](https://github.com/d-ganchar/david8_postgresql/milestones) / [Releases](https://github.com/d-ganchar/david8_postgresql/releases)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki
- [Common PostgreSQL / DuckDB functions](https://github.com/d-ganchar/david8/wiki/DQL#common-postgresql--duckdb-functions)