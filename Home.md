To install:

```bash
$ pip install david8-postgresql
```

To init PostgreSQL query builder:

```python
from david8_postgresql import get_qb

qb = get_qb()
```

### Functions

| Description   |      Examples / Tests      |  module |
|----------|:-------------:|------:|
| `strings` processing |  [test_functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_str.py) | [functions_str.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_str.py) |
| `json` processing |  [test_functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_json.py) | [functions_json.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_json.py#L79) |
| `array` processing |  [test_functions_array.py](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_functions_array.py) | [functions_array.py](https://github.com/d-ganchar/david8_postgresql/blob/main/david8_postgresql/functions_array.py) |

### etc

- [Row-level locking](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_select_with_lock.py) tests
- [Update](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_update.py) tests
- [Issues](https://github.com/d-ganchar/david8_postgresql/issues) / [Milestones](https://github.com/d-ganchar/david8_postgresql/milestones) / [Releases](https://github.com/d-ganchar/david8_postgresql/releases)