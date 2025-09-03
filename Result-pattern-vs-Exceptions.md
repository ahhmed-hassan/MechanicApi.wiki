# ADR: Choose `ErrorOr<T>` Result Pattern Over Exceptions for Error Handling

## Status
Accepted

## Context
In C#, error handling is traditionally performed using **exceptions**. While this works well for unexpected and truly exceptional conditions, it introduces challenges in our current context:

- Our application has **frequent and expected error scenarios** (e.g., validation failures, parsing issues, domain rules).
- We require **predictable performance** for certain hot paths and async workflows.
- The team aims for **explicit and self-documenting APIs**, reducing hidden control flows.
- We want to **improve reliability in async/multi-threaded scenarios**, where exceptions can lead to unobserved task failures or complexity in `Task` continuations.
- Exception overhead (stack unwinding, allocations) becomes significant under high-load conditions.

Given these factors, we evaluated using the **Result pattern (`ErrorOr<T>`)** as an alternative.


---

## Decision
We will **use the Result pattern (`ErrorOr<T>`) for expected and recoverable errors** within our domain and service layers. This means:

- Methods that can fail under normal conditions will return `ErrorOr<T>` instead of throwing exceptions.
- Errors will be **explicit in the type system**, requiring callers to handle them.
- Exceptions will remain **reserved for catastrophic or unrecoverable errors** (e.g., null reference, database connectivity issues, configuration failures).

**Example Implementation:**
```csharp
public record ErrorOr<T>(bool IsError, T? Value, string? Error);

public ErrorOr<int> ParseNumber(string input)
{
    if (int.TryParse(input, out var number))
        return new ErrorOr<int>(false, number, null);
    return new ErrorOr<int>(true, default, "Invalid number");
}
```
--- 
## Consequences
### Positive

- Explicit control flow: APIs clearly indicate which operations can fail.

- Performance improvements: Avoids exception overhead for common failures.

- Better async safety: No hidden exceptions propagating through Task.

- Testability: Easier to simulate errors and assert expected results.

### Negative

- More verbose: Callers must explicitly check for errors.

- Error propagation boilerplate: Requires patterns like:
```csharp
if (result.IsError) return result;
```

