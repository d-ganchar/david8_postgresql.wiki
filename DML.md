### RETURNING

```python
(
   qb
   .update()
   .table('movie')
   .set_('name', 'aliens')
   .where(eq('movie', ''))
   .returning('id', 'name')
).get_sql()
# UPDATE movie SET name = %(p1)s WHERE movie = %(p2)s RETURNING id, name
# {'p1': 'aliens', 'p2': ''}
```

see [Update](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_update.py) tests

### Row-level locks

```python
qb.select('*').from_table('users').limit(1).for_update()
# SELECT * FROM users LIMIT 1 FOR UPDATE
```

see [Row-level locking](https://github.com/d-ganchar/david8_postgresql/blob/main/tests/test_select_with_lock.py) tests
