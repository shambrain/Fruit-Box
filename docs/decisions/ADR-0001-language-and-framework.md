# ADR-0001: C#/.NET and Avalonia for FruitBox

- Status: Accepted for implementation planning
- Date: 2027-01-01

## Context

Image-Line identifies Delphi, C++, Free Pascal and Assembly among its native development languages. FruitBox is a separate companion process and does not need to integrate into FL Studio's internal codebase. It requires a polished desktop UI, filesystem operations, local search, OS window integration and a portable domain model.

## Decision

Use C# on .NET 10 LTS and Avalonia UI 12.2.2 (latest stable release verified on 2027-01-01). Use SQLite and platform adapters for Windows/macOS. Windows is the first implementation target; the domain model remains portable. macOS is a later, tested adapter, not an immediate parity claim.

.NET 11 is available as an active STS release; .NET 10 is deliberately selected for its LTS support horizon. Reassess the target framework when the LTS support policy changes.

Do not introduce Rust or C++ solely for perceived performance. A native helper is justified only by a measured requirement that cannot safely be met through documented .NET/OS APIs.

## Rationale

- .NET 10 is an active LTS channel in the January 2027 support snapshot.
- Avalonia 12.2.2 is compatible with modern .NET targets; Avalonia 12 supports .NET 8 and later and documents .NET 10 as the recommended target.
- Avalonia offers Windows, macOS and Linux desktop backends.
- C# is maintainable for SQLite, async filesystem work, logging and OS interop.
- No native FL Studio extension is needed for a non-invasive companion.

## Platform qualification

Avalonia's current support matrix lists Windows 10 22H2 (build 19045) as Tier 2, while Windows 11 22H2/24H2 is Tier 1. FruitBox must explicitly test its supported Windows builds, DPI, focus and accessibility behavior. Do not infer equal platform support from a successful compile.

## Consequences

- Centralize and lock package versions.
- Verify the current Avalonia stable patch and release notes before implementation and each release.
- Test overlay/window integration separately on every OS.
- Any future native helper requires a documented boundary and compatibility reason.
