# Concurrency patterns
## Task-based Asynchronous Pattern
**Task-based asynchronous pattern** is used on server side of application to implement asynchronous operations, allowing the server to handle multiple requests concurrently without blocking threads. This approach uses a single method to represent the initiation and completion of an asynchronous operation.
Patterns is used for operations that involve external sources or I/O operations.
## Optimistic concurrency
 Application implements optimistic concurrency, which assumes that concurrency conflicts are relatively rare. In contrast to pessimistic approaches - which lock data up-front and only then proceed to modify it - optimistic concurrency takes no locks, but arranges for the data modification to fail on save if the data has changed since it was queried.
Pattern is used for all database rows to manage time of edit to save consistency and prevent from wrong updates.
