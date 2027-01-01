# Engine extensions and adapters

Ergondesu provides built-in language engines and a separate v1 protocol for
local diagnostics adapters. A manifest describes a tool. It cannot authorize
execution or file access.

## Local diagnostics adapters

Use `ergondesu adapter register` to copy metadata to a user-managed catalog
outside the analyzed workspace. `discover` and `describe` read metadata
without launching the executable. On Linux and Windows, `probe` requires
an explicit executable grant and performs a handshake. `diagnose` also
requires a matching source workspace grant for one file. Grants apply to one
invocation. Only run reviewed tools. The child can access other resources
with your account's permissions.

See the [working example](../examples/adapters/todo-markers/README.md) for
commands, limits and revocation. Registering a diagnostics adapter does not
add a parser to the built-in review pipeline.

## Built-in adapters

An adapter reuses a native parser or an explicitly configured local executable.
`codeforge-engines` registers each adapter, discovers its executable, builds a
structured command with separate arguments, runs it through the bounded
process runner, and converts validated output into protocol diagnostics and
verification results. The application policy layer — not the adapter — decides
whether a command may execute and within which workspace boundary. See
[Engines](ENGINES.md) and [Tool adapters](tool-adapters.md).

## Adding a built-in adapter

1. Reuse a native parser or an explicitly configured local executable.
2. Add discovery and implementation through `codeforge-engines`.
3. Build structured executable/argument commands through the existing runner.
4. Validate untrusted output and convert it into protocol diagnostics/evidence.
5. Produce previews through existing transformation/transaction boundaries.
6. Test unavailable tools, timeout, malformed output and path handling.
7. Document tool installation, license and what its results do not establish.

Do not promote a tool finding to successful build/test/equivalence evidence.
Keep heavy runtimes external and opt-in. Do not require a service or a network connection. See [Engines](ENGINES.md), [Security](SECURITY.md) and
[Development](DEVELOPMENT.md).
