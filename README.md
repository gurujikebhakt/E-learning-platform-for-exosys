# Student contact form

Migrated here after I lost access to my college email upon graduation and could no longer access the original project. The HTML form survives. Its PHP submission handler is missing.

## New Python exercise

Check that a student name contains at least one non-space character. Save the example as `exercise.py` and run `python exercise.py` with Python 3.8 or later.

```python
def has_name(name):
    return bool(name.strip())

assert not has_name('   ')
print(has_name(' Alex '))
```

Expected output is `True`.
