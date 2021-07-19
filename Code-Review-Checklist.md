# Automatable

These checks should be implemented as part of the build and enforced automatically.

- Solution builds with no warnings.
- Code meets all lint/static analysis rules.
- All automated tests pass.

# Database Schema

All strings have a fixed length, unless there is a genuine reason to use `nvarchar(max)`.

```cs
[StringLength(200)]
public string CustomerName { get; set; }
```

Foreign keys are indexed.

```cs
[Index]
public Company Employer { get; set; }
```

The `down` migration completely reverses the `up` **with no data loss**.

# Entities

- Define foreign key properties.
- Provide a test data generator for new entities and properties.