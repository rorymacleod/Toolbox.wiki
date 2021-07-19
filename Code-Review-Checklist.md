# Automatable

These checks should be implemented as part of the build and enforced automatically.

- Solution builds with no warnings.
- Code meets all lint/static analysis rules.
- All automated tests pass.

# Database Schema

- All strings have a fixed length, unless there is a genuine reason to use `nvarchar(max)`.
- Foreign keys are indexed.
- The `down` migration completely reverses the `up` **with no data loss**.

# Entities

- Define foreign key properties.
- Provide a test data generator for new entities and properties.