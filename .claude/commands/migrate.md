---
description: Create a Laravel migration
argument-hint: table or feature name
allowed-tools: ["Bash", "Edit", "Read", "Glob", "Grep"]
---

Create a migration for: $ARGUMENTS

1. Generate the migration with a descriptive name:
   `php artisan make:migration create_<table>_table` or `add_<column>_to_<table>`

2. Edit the migration file to add:
   - Proper column types with appropriate constraints
   - Foreign keys with `constrained()` and cascade rules
   - Indexes on frequently queried columns
   - Use Enum classes for enum columns when applicable

3. If this migration relates to a model:
   - Update the model's `$fillable` array with new columns
   - Add relationship methods if foreign keys were added
   - Add casts for dates, enums, or JSON columns

4. Run the migration:
   `php artisan migrate`

5. If migration fails, read the error, fix, and run:
   `php artisan migrate:rollback` then `php artisan migrate`
