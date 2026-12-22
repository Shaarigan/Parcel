# CODING GUIDELINES

## Introduction
This document outlines the coding standards and style guidelines for the Hamper Core project. Adherence to these guidelines ensures consistency, maintainability, and performance across the codebase.

## Licensing
All source files must include the mandatory SOE AGPLv3 licensing header at the top of the file.

Example:
```csharp
// Licensed to Schroedinger Entertainment (SOE) under the terms of the AGPLv3
// Licensed to you by SOE under the terms of the AGPLv3 or another OSI-approved license
```

## Namespace & Project Structure
Namespaces follow the pattern `Soe.<Module>`, where `<Module>` corresponds to the specific functionality or component.

Example:
- `Soe.Storage`
- `Soe.Utility.Math`
- `Soe.Crypto`

## Code Style

### Braces & Control Structures
The project uses a hybrid approach to balance structural clarity with vertical compactness, aiming for **maximum information density with minimum vertical noise**.

#### General Style
The project uses the **Allman style** (braces on a new line) for classes, methods, and the primary blocks of control structures.

#### Control Structures (`if`, `while`, `for`)
- **Primary Block**: The first block of any control structure (e.g., the `if` in an `if/else` chain) must use a dedicated block with braces on a new line.
- **Chained Structures**: Subsequent control structures in a chain (like `else if`) should follow the same pattern with braces.
- **Simple `else`**: For pure `else` statements, if the instruction is simple and can be comfortably completed in a single line, it may be written without braces on the same line as the `else`. If multiple lines are needed, use the standard braced block.
- **Loop Preference**: For infinite loops, prefer `for (; ;)` over `while (true)`.

```csharp
if (condition)
{
    // Standard block
}
else if (otherCondition)
{
    // Chained block
}
else return defaultValue; // Single-line else for simplicity
```

```csharp
for (; ;)
{
    // Infinite loop
}
```

#### Switch Statements
- **General Style**: Use the **Allman style** for the `switch` statement itself.
- **Case Labels**: 
    - For cases with multiple statements, use a dedicated block with braces on a new line (indented).
    - For cases with a single statement, the statement may be written on the same line as the `case` label.

```csharp
switch (value)
{
    case ValueA:
    {
        // Multi-line block
        DoSomething();
        DoSomethingElse();
    }
    case ValueB: return result; // Single-line case
    default:
    {
        // Multi-line default
    }
}
```

#### Control Flow & Organization
- **`goto` Usage**: Use `goto` when it simplifies complex control flow, such as breaking out of deep nesting. This can improve readability by reducing indentation levels.
- **Label Placement**: Place `goto` labels in the same column as the braces of the enclosing block. Use an additional line break before the label if it helps clarify the jump's destination.
- **`#region` Usage**: Use `#region` blocks to maintain clarity in large methods or complex structures (e.g., large `switch` statements).
- **Switch Statement Organization**: Wrap each `case` or group of `case` statements in a `#region` with a descriptive name that explains the purpose of that logic block.

```csharp
public void SomeCalculation() 
{ 
    if(condition)
    {
        if(condition)
        {
            DoSomething();
        }
        else goto Error;
    }
    
    DoSomethingElse();
    
Error:
    DoSomethingOnError();
}
```


#### Getters and Setters
- **Simple**: For simple properties, a single-line block is preferred to reduce vertical noise.
- **Complex**: For properties with logic, use a multi-line block with the opening brace on a new line.

```csharp
public int Position 
{ 
    get { return position; } 
}

public string Name
{
    get
    {
        // Complex logic
        return _name;
    }
}
```

### Naming Conventions
- **Public Members**: Use `PascalCase` for public classes, methods, properties, constants, and enums.
- **Private Fields**: Use `camelCase` for private fields (e.g., `private readonly IFileProvider provider;`).
- **Parameters**: Use `camelCase` for method parameters.
- **Local Variables**: Use `camelCase`.

### Partial Classes
The project uses `partial` classes to support modularity and separation of concerns (e.g., separating core logic from extended functionality or generated code).

## Visibility & Conditional Compilation
To support different build configurations and API visibility, use conditional compilation macros. Visibility is typically controlled via `EXPORT_HAMPER_CORE_<MODULE>`.

Example:
```csharp
#if EXPORT_HAMPER_CORE_STORAGE
public
#else
internal
#endif
readonly ref struct FileDescriptor
```

## Performance Best Practices

### Inlining
For small, frequently called methods, use the `[MethodImpl(MethodImplOptions.AggressiveInlining)]` attribute to suggest inlining to the compiler.

### Memory Management & Modern C#
- Prefer `Span<T>` and `ReadOnlySpan<T>` for efficient memory access and to minimize allocations.
- Use `readonly ref struct` for types that should be stack-allocated and cannot be boxed.
- Utilize `ValueTuple` for returning multiple values efficiently.

## Documentation Standards
All public members must be documented using XML documentation comments (`/// <summary>`).

Example:
```csharp
/// <summary>
/// Represents a provider instance operating on a single file of the underlying data source
/// </summary>
```

When necessary, use ReSharper suppressions to handle specific warnings (e.g., `// ReSharper disable InvalidXmlDocComment`).

## Generics & Constraints
When using generics, apply strict constraints to ensure type safety and performance, especially when working with value types.

Example:
```csharp
public static ValueTuple<BigNumber, UInt64> Add<BigNumber>(this BigNumber b, BigNumber c)
    where BigNumber : struct, IBigNumber
```
