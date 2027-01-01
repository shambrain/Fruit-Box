# ADR-0001: C#/.NET and Avalonia for FruitBox

- Status: Accepted for implementation planning
- Date: 2027-01-01

## Context

Image-Line identifies Delphi, C++, Free Pascal and Assembly among its native development languages. FruitBox is a separate companion process and does not need to integrate into FL Studio's internal codebase. It requires a polished desktop UI, filesystem operations, local search, OS window integration and a portable domain model.

## Decision

Use C# on .NET 10 LTS and Avalonia UI 12. Use SQLite and platform adapters for Windows/macOS. Windows is the first implementation target; the domain model remains portable. macOS is a later, tested adapter, not an immediate parity claim.

Do not introduce Rust or C++ solely for perceived performance. A native helper is justified only by a measured requirement that cannot safely be met through documented .NET/OS APIs.

## Rationale

- .NET 10 is an active LTS channel in the January 2027 support snapshot.
- Avalonia supports Windows, macOS and Linux desktop targets and is suitable for Visual Studio workflows.
- C# is maintainable for SQLite, async filesystem work, logging and OS interop.
- No native FL extension is needed for a non-invasive companion.

## Consequences

- Centralize and lock package versions.
- Verify Avalonia platform support tiers and DPI behavior before declaring OS support.
- Test overlay/window integration separately on every OS.
- Any future native helper requires a documented boundary and compatibility reason.
