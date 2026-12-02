# Testrapport

## Resultat

### Enhetstester

**2026-12-02**

858 passed, 90 warnings in 58.15s

warnings summary:

```
tests/unit/search/test_global_search.py: 18 warnings
tests/unit/user/test_controllers.py: 8 warnings
tests/unit/user/test_forms.py: 1 warning
  <PATH>\flaskbb\.venv\Lib\site-packages\wtforms\fields\core.py:427: DeprecationWarning: Passing SelectField choices as tuples is deprecated and will be removed in wtforms 3.4. Please use SelectChoice instead.
    return self.field_class(*self.args, **kw)

tests/unit/search/test_global_search.py: 2 warnings
tests/unit/management/test_management_views.py: 60 warnings
  <PATH>\flaskbb\.venv\Lib\site-packages\wtforms\widgets\core.py:438: DeprecationWarning: Yielding raw tuples from iter_choices() or iter_groups() is deprecated; yield Choice instances instead. Will be removed in WTForms 4.0.
    for choice in field._iter_choices_normalized():

tests/unit/test_migrations.py::test_group_roles_migration_moves_flags_and_permissions_to_rows[True]
  <PATH>\flaskbb\.venv\Lib\site-packages\alembic\operations\batch.py:298: UserWarning: Unnamed CHECK constraint on reflected table 'groups' is being omitted from the table recreate; pass the constraint explicitly using batch_alter_table.table_args.  Naming CHECK constraints avoids this going forward.
    util.warn()
```

### Manuella tester

**2026-12-02**

Körde lokalt i docker container

- Logga in
  - Går att logga in med admin inloggningsuppgifterna.
  - Får felmeddelande när fel användarnamn eller lösenord anges.
