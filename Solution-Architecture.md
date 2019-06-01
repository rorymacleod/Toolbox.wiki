# Tidy Architecture

Clean Architecture, coined by [Robert C Martin](https://blog.cleancoder.com/), is an architectural that emphasises separation of concerns and tight control of dependencies between components (reading [Uncle Bob's brief introduction](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) is recommended). It is often illustrated with this diagram:

[[https://github.com/rorymacleod/Toolbox/blob/master/docs/clean-architecture.jpg|alt=The Clean Architecture, Robert C Martin]]

**Tidy Architecture** is not as good as Clean Architecture, but it is more pragmatic, easier to implement, and easier to live with. It stays consistent to the principles in Uncle Bob's description, while making the following adjustments:

- To work better in ASP.NET Core controllers, there are no "ports and adapters" around use cases. The use case object is passed parameters wrapped in a *Command* object, and optionally returns a *Response* object.
- To work better with Entity Framework, the entities do not contain business logic, and the division between the entities and the database is somewhat blurred.

# Interaction

# Business logic

- Stateless and thread-safe.

Use cases

Implementors

Integrations

Data model

Data access


