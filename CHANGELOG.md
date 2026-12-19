# Changelog

All notable changes to **D20Tek.Blazor.BrowserStorage** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.6] - Unreleased

### Changed
- Updated the .NET 10 Microsoft.AspNetCore and Microsoft.Extensions package references to 10.0.16.
- Pinned `Microsoft.AspNetCore.Components.Web` to 10.0.16 for the net10.0 testing package so bUnit's older transitive lower bound cannot select an outdated Components package.

### Security
- Updated the transitive `Microsoft.Extensions.Validation` dependency to 10.0.16 to address high-severity denial-of-service advisory [GHSA-rqwp-67g9-2w53](https://github.com/advisories/GHSA-rqwp-67g9-2w53).

## [1.1.5] - Cookie Storage Service

### Changed
- Updated package references to latest .net10 versions.
- Producing last build before updating to .net11.

## [1.1.5] - Cookie Storage Service

### Added

- **`ICookieStorageService`** — a new typed, async storage service for browser cookies that mirrors the shape of `ILocalStorageService` and `ISessionStorageService`. Reads and writes go through `document.cookie` via JS interop, and the configured `BrowserStorageOptions.KeyPrefix` / `JsonOptions` are honored the same way as the other storage services.
- **`CookieStorageOptions`** for configuring cookie attributes applied by `ICookieStorageService`: `DefaultExpiration`, `Path`, `Domain`, `SameSite` (via the new `CookieSameSiteMode` enum), and `Secure`.
- **`AddCookieStorage`** extension on `IServiceCollection` for registering `ICookieStorageService`, with optional `BrowserStorageOptions` and `CookieStorageOptions` configuration delegates and a configurable DI lifetime.
- **`InMemoryCookieStorageService`** in `D20Tek.Blazor.BrowserStorage.Testing`, implementing both `ICookieStorageService` and `IInMemoryStorage` for seeding/inspection in tests.
- New `D20Tek.Blazor.BrowserStorage.Testing` DI extensions: `AddInMemoryCookieStorage`, `GetInMemoryCookieStorage`, and `ReplaceWithInMemoryCookieStorage`.
- New `AddCookieStorage` and `GetCookieStorage` extensions on bUnit `BunitContext` (`BrowserStorageTestContextExtensions`) for registering and resolving the in-memory cookie storage service in component tests.
- New **CookieConsent** sample application (`samples/CookieConsent`) demonstrating `ICookieStorageService` through a cookie-consent banner, with companion tests in `tests/CookieConsent.Tests`.

### Notes

- Unlike `localStorage` and `sessionStorage`, browsers do not raise a native change event for cookie writes made in other tabs, so `ICookieStorageService.Changed` only fires for writes and removals performed through the same service instance.
- Only script-accessible (non-`HttpOnly`) cookies can be read or written through this service, since it is implemented via `document.cookie`.

## [1.1.4] - Nuget trusted publishing

### Added

- `StorageResult<T>.LogIfFailure(ILogger? logger = null)` and `StorageResult.LogIfFailure(ILogger? logger = null)` convenience methods. When the result represents a failure, the `ErrorMessage` is logged as an error through the supplied `ILogger`; if no logger is provided, the message is written to the console. Successful results are a no-op. This makes it easy to surface storage failures from calling code without hand-rolling `if (result.IsSuccess is false)` checks at every call site.

### Changed
- Updated nuget-release script to use nuget trusted publishing.
- Updated package references to latest versions.

## [1.1.3] - Blazor.BrowserStorage.Testing package release

### Added

- New companion package **`D20Tek.Blazor.BrowserStorage.Testing`** that provides:
  - In-memory implementations of `ILocalStorageService` and `ISessionStorageService` that mirror the real service's serialization, key-prefixing, `StorageResult`, and `Changed`-event semantics. The classes are public and expose parameterless, `BrowserStorageOptions`, and `IOptions<BrowserStorageOptions>` constructors so they can be used with or without DI.
  - An `IInMemoryStorage` test surface with `Snapshot`, single- and bulk-`Seed` overloads (raw and typed), `Clear`, `SimulateUnavailable`, `RestoreAvailable`, and `RaiseExternalChange` (cross-tab simulation) helpers.
  - A `RecordChanges` extension on `IBrowserStorageService` that subscribes to `Changed`, returns an `IDisposable`, and exposes a thread-safe live list of captured events — works with both the in-memory services and the real `WebStorageService`.
  - Framework-agnostic `IServiceCollection` extensions: `AddInMemoryBrowserStorage`, `AddInMemoryLocalStorage`, `AddInMemorySessionStorage`, `GetInMemoryLocalStorage`, `GetInMemorySessionStorage`, and `ReplaceWithInMemoryBrowserStorage` / `ReplaceWithInMemoryLocalStorage` / `ReplaceWithInMemorySessionStorage` for swapping real registrations in `WebApplicationFactory` and similar hosts.
  - bUnit `BunitContext` extensions: `AddBrowserStorage`, `AddLocalStorage`, `AddSessionStorage`, `GetLocalStorage`, and `GetSessionStorage`.
- New documentation: [`docs/testing.md`](docs/testing.md).
- **`StorageResult` (non-generic)** result type for storage mutations, with `IsSuccess`, `ErrorMessage`, and `Success` / `Failure(string)` factory members.
- **`ErrorMessage`** property on `StorageResult<T>`; populated on failure paths for `GetAsync<T>` (unavailable storage, corrupt/mismatched JSON, missing key).
- **`IsAvailableAsync`** on `IBrowserStorageService` for probing whether the underlying browser storage is usable (private mode, disabled site data, quota exhausted). The result is cached and concurrency-safe.
- Argument validation on public methods and DI extensions (null/empty keys, null enumerables, null `IServiceCollection`).
- Corrupt-value protection in `GetAsync<T>` — malformed JSON, type mismatch, and wrong-shape payloads now return a failure result instead of throwing.
- Configurable DI service lifetimes (`Scoped`, `Singleton`, `Transient`) on `AddBrowserStorage`, `AddLocalStorage`, and `AddSessionStorage`.
- Multi-targeting for `.NET 9.0` and `.NET 10.0`.
- Symbol package (`.snupkg`) generation and source embedding for consumer debugging.
- New documentation: `docs/api-reference.md`, `docs/getting-started-detailed.md`, `docs/blazored-migration.md`.
- Sample applications: `PreferenceDashboard` and `SampleQuiz`.
- `[RequiresUnreferencedCode]` / `[RequiresDynamicCode]` annotations on `GetAsync<T>`, `SetAsync<T>`, and `SetMultipleAsync` so consumers building with trimming or AOT get an actionable warning at their call site pointing them at `BrowserStorageOptions.JsonOptions.TypeInfoResolver`. Reflection-based JSON is still used at runtime; a source-generated `JsonTypeInfo<T>` overload path is planned as a follow-up.

### Changed

- Bumped bUnit reference to `2.9.0` and `Microsoft.Extensions.*` on the `net9.0` target to `9.0.12` to align with bUnit 2.9.0's transitive requirements.
- **BREAKING**: `IBrowserStorageService.SetAsync<T>` now returns `ValueTask<StorageResult>` instead of `ValueTask`.
- **BREAKING**: `IBrowserStorageService.RemoveAsync` now returns `ValueTask<StorageResult>` instead of `ValueTask`.
- **BREAKING**: `IBrowserStorageService.ClearAsync` has been renamed to `ClearAllAsync` and now returns `ValueTask<StorageResult>` instead of `ValueTask`. The rename clarifies that the method wipes the entire browser storage area for the current origin — including keys written by other libraries — and does not honor the configured `KeyPrefix`. To delete only keys owned by this service, enumerate `GetKeysAsync` and call `RemoveAsync` for each.
- **BREAKING**: `BrowserStorageServiceBulkExtensions.SetMultipleAsync` and `RemoveMultipleAsync` now return `ValueTask<StorageResult>` with fail-fast semantics — the first failing per-item result is returned and remaining items are not attempted.
- **BREAKING**: `StorageResult<T>.Success` property was renamed to `IsSuccess` (from the initial API).
- `SetAsync<T>` no longer throws on JS interop failures (quota exceeded, storage disabled). Failures are surfaced through `StorageResult.ErrorMessage` instead.
- When storage is unavailable, mutations return a failure result rather than silently no-op'ing.

### Fixed

- Concurrency-safe availability probe using `Lazy<Task<bool>>` — the probe now runs only once even under concurrent callers.
- Availability probe now treats `JSDisconnectedException` and prerender `InvalidOperationException` ("JavaScript interop calls cannot be issued at this time...") as unavailable rather than propagating. `SetAsync`, `RemoveAsync`, and `ClearAllAsync` also catch `JSDisconnectedException` and return a failure `StorageResult`, so consumers using mixed render modes no longer see raw interop exceptions.
- `Changed` event subscription is now race-safe: concurrent `add` accessors can no longer double-initialize the JS listener module. The fire-and-forget initialization also observes failures instead of silently swallowing them.
- `BrowserStorageOptions.JsonOptions` is frozen (`MakeReadOnly`) when the service is constructed, so post-registration mutation cannot silently change (de)serialization behavior at runtime.

## [1.0.2] - Initial release

### Added

- `ILocalStorageService` and `ISessionStorageService` with typed, async CRUD (`GetAsync<T>`, `SetAsync<T>`, `RemoveAsync`, `ClearAllAsync`).
- `StorageResult<T>` for result-based reads instead of exceptions on missing keys.
- `ContainsKeyAsync`, `LengthAsync`, `GetKeysAsync` query methods.
- `Changed` event with `StorageChangedEventArgs`.
- Bulk extension methods `SetMultipleAsync` and `RemoveMultipleAsync`.
- `BrowserStorageOptions` with `KeyPrefix` and custom `JsonOptions`.
- DI registration extensions: `AddBrowserStorage`, `AddLocalStorage`, `AddSessionStorage`.
