# Performance

Find the measured bottleneck and fix it. Adapted from
analyzing-dotnet-performance-antipatterns; the method is stack-agnostic, the recipes
are C#/.NET.

## When

* Hot paths, or code with a stated performance requirement.
* Not for cold code: avoid premature optimization. On non-.NET stacks, measure before
  claiming a win, and keep the measured delta with the change.

## Scan (C#/.NET)

Match code signals to pattern topics:

| Signal | Topic |
|---|---|
| `async`, `await`, `Task`, `ValueTask` | async patterns |
| `Span<`, `Memory<`, `stackalloc`, `ArrayPool`, `.Substring(`, `.Replace(`, `.ToLower()`, `+=` in loops, `params` | memory and strings |
| `Regex`, `[GeneratedRegex]` | regex |
| `Dictionary<`, `List<`, `.ToList()`, LINQ methods | collections and LINQ |
| `JsonSerializer`, `HttpClient`, `Stream` | IO and serialization |
| always | structural: unsealed classes checked regardless of signals |

Core recipes (run for every detected category):

```bash
grep -rn --include='*.cs' '\.IndexOf("' FILE                 # missing StringComparison
grep -rn --include='*.cs' -E '\.(StartsWith|EndsWith)\(' FILE
grep -rn --include='*.cs' -E '\.ToLower\(\)|\.ToUpper\(\)' FILE
grep -rn --include='*.cs' '\.Replace(' FILE                  # chained Replace allocations
grep -rn --include='*.cs' 'params ' FILE                     # params array allocation
grep -rn --include='*.cs' -E '\.(Select|Where|OrderBy|GroupBy)\(' FILE  # LINQ on hot path
grep -rn --include='*.cs' 'new (Dictionary|List)<' FILE      # per-call allocation
grep -rn --include='*.cs' 'RegexOptions.Compiled' FILE       # compiled regex budget
grep -rn --include='*.cs' 'new Regex(' FILE                  # per-call regex
grep -rn --include='*.cs' -E '\bclass[[:space:]]' FILE | grep -vE '\b(sealed|abstract|static)\b'  # unsealed
```

## Scan Rules

* Exact counts from recipes, never estimates. Emit a scan execution checklist (each
  recipe and its hit count) before classifying findings.
* A result of 0 hits is valid and valuable: it confirms good practice.
* **Verify the inverse:** absence patterns count both sides and report the ratio.
  0/185 unsealed is systematic; 12/15 is a consistency fix.
* **Cross-file consistency:** an optimised pattern in one file means check siblings
  (same directory, interface, or base class) for the un-optimised equivalent.
* **Compound allocation:** branched `.Replace()` chains (report executable-path cost
  separately from static call-site count), cross-method chaining (total chain cost as
  one finding), compound `+=` with embedded allocating calls, and `string.Format`
  literals (fixable) versus resource-loaded format strings (not fixable).

## Severity

| Severity | Criteria | Action |
|---|---|---|
| Critical | Deadlocks, crashes, security, >10x regression | Must fix |
| Moderate | 2-10x improvement opportunity | Should fix on hot paths |
| Info | Pattern applies but code may not be hot | Consider if profiling shows impact |

* Hot-path findings elevate to their maximum severity.
* Scale escalation: 11-50 instances escalate Info to Moderate; 50+ flag as a
  codebase-wide systematic issue.

## Critical Patterns

The 17 patterns that cause deadlocks, order-of-magnitude regressions, or excessive
allocations:

1. Sync-over-async: never block on async (`.Result`, `.Wait()`)
2. Never await a `ValueTask` multiple times
3. `Span<T>` / `AsSpan` instead of `Substring` for slicing
4. `ArrayPool<T>` for temporary buffers
5. Avoid `stackalloc` in loops
6. Avoid boxing value types
7. `StringComparison.Ordinal` for non-linguistic comparisons
8. Source-generated regex `[GeneratedRegex]` over `new Regex`
9. Avoid nested quantifiers (catastrophic backtracking)
10. `TryGetValue` instead of `ContainsKey` plus indexer
11. Avoid LINQ in hot paths (fine elsewhere: vectorised since .NET 7)
12. Do not iterate `IEnumerable` multiple times
13. System.Text.Json source generator over reflection
14. Cache `JsonSerializerOptions`
15. Reuse `HttpClient` instances (check `IHttpClientFactory` first)
16. `SearchValues<T>` for repeated set searches
17. Seal classes for devirtualisation

## Pitfalls

| Pitfall | Correct approach |
|---|---|
| Flagging every `Dictionary` for `FrozenDictionary` | Only when never mutated after construction |
| `Span<T>` in async methods | Use `Memory<T>` in async; `Span<T>` in sync hot paths only |
| Blanket LINQ bans | LINQ is fine in infrequently run code |
| `ConfigureAwait(false)` in app code | Library code only; not primarily a performance concern |
| `ValueTask` everywhere | Only hot paths with frequent synchronous completion |
| `[GeneratedRegex]` for dynamic patterns | Only when the pattern is a compile-time literal |
| `unsafe` for micro-optimisations | Never; `Span<T>`, `stackalloc`, `ArrayPool` cover most needs |

## Report Format

Keep findings compact, grouped by severity (Critical → Moderate → Info), not by file.
Each finding: ID and title with instance count, one-line impact, files as an inline
list, one-line fix, caveat only if non-obvious. No before/after code for trivial fixes
(a keyword or parameter change). Merge findings that share the same fix. End with a
summary table (severity, count, top issue) and a disclaimer: findings are generated
and non-deterministic; verify with benchmarks and human review before production use.