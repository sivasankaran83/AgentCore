# Contributing to AgentCore

Thank you for your interest in contributing to AgentCore.

## Prerequisites

- .NET 10 SDK
- A code editor with EditorConfig support (Visual Studio 2022, VS Code with C# extension, Rider)

## Building

```bash
dotnet build AgentCore.sln
```

## Running Tests

```bash
dotnet test AgentCore.sln
```

## Code Style

Code style is enforced by `.editorconfig` at the repository root.
All rules are derived from the conventions used in `dotnet/aspnetcore` and `dotnet/runtime`.

Key rules:

- Use `file-scoped namespace` declarations.
- Use explicit types (`int`, `string`) for built-in types. Use `var` only when the type is apparent from the right-hand side.
- Private instance fields: `_camelCase`. Private static fields: `s_camelCase`.
- Interfaces must start with `I`.
- Type parameters must start with `T`.
- Always use braces for control flow blocks, even single-line bodies.
- No inline `var` declarations in control flow conditions.

## Project Structure Rules

- `src/AgentCore/` -- core abstractions only. No concrete implementations. No library references beyond .NET platform packages.
- `src/AgentCore.Hosting/` -- wires defaults. References all default implementation packages.
- All other `src/` packages -- one interface implementation per package. References `AgentCore` core only, never cross-aspect references.
- `test/` -- test projects. Reference `AgentCore` and `AgentCore.Testing` only, plus the agent under test.
- `samples/` -- sample consumer solutions. Treated as read-only reference implementations.

## Package Versioning

All package versions are centralized in `Directory.Packages.props`.
Do not add `Version` attributes to `PackageReference` elements in `.csproj` files.

## Submitting Changes

1. Fork the repository and create a branch from `main`.
2. Make your change and add tests that cover the new behavior.
3. Verify `dotnet build` and `dotnet test` pass with no warnings.
4. Open a pull request with a clear description of the change and the motivation behind it.

## Reporting Issues

Use GitHub Issues. Include the AgentCore version, .NET SDK version, and a minimal reproduction.
