---
name: analyzing-dotnet-performance-antipatterns
description: "Scans C# for ~50 performance anti-patterns across async, memory, strings, regex, collections, LINQ, and structure. Use when auditing hot paths."
---

# .NET Performance Patterns

Scan C#/.NET code for performance anti-patterns and produce prioritized findings with concrete fixes.

For details, see:

- [references/critical-patterns.md](./references/critical-patterns.md): 17 critical patterns (deadlocks, order-of-magnitude regressions)
- [references/async-patterns.md](./references/async-patterns.md): async/Task/ValueTask patterns
- [references/memory-and-strings.md](./references/memory-and-strings.md): Span/Memory/string allocation patterns
- [references/regex-patterns.md](./references/regex-patterns.md): regex patterns
- [references/collections-and-linq.md](./references/collections-and-linq.md): collection and LINQ patterns
- [references/io-and-serialization.md](./references/io-and-serialization.md): I/O and serialization patterns
- [references/structural-patterns.md](./references/structural-patterns.md): class-shape absence patterns

## When to Use

- Reviewing C#/.NET code for performance optimization opportunities
- Auditing hot paths for allocation-heavy or inefficient patterns
- Systematic anti-pattern scan of a component before optimizing it

## When Not to Use

- **Algorithmic complexity analysis**: this skill targets API usage patterns, not algorithm design
- **Code not on a hot path** with no performance requirement: avoid premature optimization

## Workflow

### Step 1: Load the Critical Reference

Resolve paths from the directory that contains this `SKILL.md`, not from the workspace.
Load this reference first: `references/critical-patterns.md`. If a direct read fails,
list this skill's `references/` directory once and retry only when the listing shows the
expected file. Do not use workspace file or text search to locate the skill installation.

### Step 2: Detect Code Signals and Select Topic References

Scan the code for signals. Load only the
topic references selected by scan depth:

| Signal in Code | Topic Reference |
|----------------|-----------------|
| `async`, `await`, `Task`, `ValueTask` | `async-patterns.md` |
| `Span<`, `Memory<`, `stackalloc`, `ArrayPool`, `string.Substring`, `.Replace(`, `.ToLower()`, `+=` in loops, `params` | `memory-and-strings.md` |
| `Regex`, `[GeneratedRegex]`, `Regex.Match`, `RegexOptions.Compiled` | `regex-patterns.md` |
| `Dictionary<`, `List<`, `.ToList()`, `.Where(`, `.Select(`, LINQ methods, `static readonly Dictionary<` | `collections-and-linq.md` |
| `JsonSerializer`, `HttpClient`, `Stream`, `FileStream` | `io-and-serialization.md` |
| (always) | `structural-patterns.md`: unsealed classes checked regardless of signals |

**Scan depth controls scope:**

- `critical-only`: only the critical reference
- `standard` (default): critical + topic references matching detected signals
- `comprehensive`: all topic references

If a selected reference remains unavailable after retry, use the inline recipes in Step 3
for that category and include `Reference coverage: reduced; unavailable: <paths>; used
inline recipes for missing references.` in the final report, with `<paths>` replaced by
the missing relative paths of the selected references only.

### Step 3: Scan and Report

For files under 500 lines, read the whole file first, then use grep to confirm counts
and catch patterns you might miss visually. Run each loaded reference's `## Detection`
recipes and the core recipes below. Report exact counts, not estimates.

**Core scan recipes** (fallback when a reference is unavailable):

```bash
# Strings & memory
grep -rn --include='*.cs' '\.IndexOf("' FILE              # Missing StringComparison
grep -rn --include='*.cs' '\.Substring(' FILE             # Substring allocations
grep -rn --include='*.cs' -E '\.(StartsWith|EndsWith)\(' FILE  # Missing StringComparison
grep -rn --include='*.cs' -E '\.ToLower\(\)|\.ToUpper\(\)' FILE  # Culture-sensitive + allocation
grep -rn --include='*.cs' '\.Replace(' FILE               # Chained Replace allocations
grep -rn --include='*.cs' 'params ' FILE                  # params array allocation

# Collections & LINQ
grep -rn --include='*.cs' -E '\.(Select|Where|OrderBy|GroupBy)\(' FILE  # LINQ on hot path
grep -rn --include='*.cs' -E '\.(All|Any)\(' FILE               # LINQ on string/char
grep -rn --include='*.cs' -E 'new (Dictionary|List)<' FILE      # Per-call allocation
grep -rn --include='*.cs' 'static readonly Dictionary<' FILE    # FrozenDictionary candidate

# Regex
grep -rn --include='*.cs' 'RegexOptions.Compiled' FILE           # Compiled regex budget
grep -rn --include='*.cs' 'new Regex(' FILE                      # Per-call regex
grep -rn --include='*.cs' 'GeneratedRegex' FILE                  # Positive: source-gen regex

# Structural (unique type identities: partial parts count once)
grep -rhn --include='*.cs' -E '\bclass[[:space:]]' FILE | grep -vE '\b(sealed|abstract|static)\b' | grep -oE 'class[[:space:]]+[A-Za-z_@][A-Za-z0-9_]*' | sort -u   # Unsealed classes
grep -rhn --include='*.cs' -E '\bsealed[[:space:]]+(partial[[:space:]]+)?class[[:space:]]' FILE | grep -oE 'class[[:space:]]+[A-Za-z_@][A-Za-z0-9_]*' | sort -u   # Sealed (incl. `sealed partial`)
grep -rn --include='*.cs' ': IEquatable' FILE                     # Positive: struct equality
```

**Rules:**

- Run every relevant recipe for each detected category
- **Emit a scan execution checklist** before classifying findings: list each recipe and its hit count
- A result of **0 hits** is valid and valuable (confirms good practice)

**Verify-the-Inverse Rule:** For absence patterns, always count both sides and report the
ratio (e.g., "N of M classes are sealed"). The ratio determines severity: 0/185 is
systematic, 12/15 is a consistency fix.

**Cross-File Consistency Check:** If an optimized pattern is found in one file, check
whether sibling files (same directory, same interface, same base class) use the
un-optimized equivalent. Flag as Moderate with the optimized file as evidence.

**Compound Allocation Check**: multi-allocation patterns that single-line recipes miss:

1. **Branched `.Replace()` chains:** methods that call `.Replace()` across multiple `if/else` branches: report the cost of the executable path per invocation (one call executes at most one branch, so summing across branches overstates it), and report it separately from the static call-site count. A call site is not an allocation: `Replace` returns the original string when the match is absent. These counts can justify a clear-win PR without benchmarks, so keep executable-path cost and static site count as two distinct numbers in the report.
2. **Cross-method chaining:** a public method delegates to another method that itself allocates intermediates (e.g., A calls B which does 3 regex replaces, then A calls C): report the total chain cost as one finding.
3. **Compound `+=` with embedded allocating calls:** `result += $"...{Foo().ToLower()}"` is 2+ allocations (interpolation + ToLower + concatenation): flag the compound cost, not just the `.ToLower()`.
4. **`string.Format` specificity:** distinguish resource-loaded format strings (not fixable) from compile-time literal format strings (fixable with interpolation). Enumerate the actionable sites.

### Step 4: Classify and Prioritize Findings

| Severity | Criteria | Action |
|----------|----------|--------|
| **Critical** | Deadlocks, crashes, security vulnerabilities, >10x regression | Must fix |
| **Moderate** | 2-10x improvement opportunity, best practice for hot paths | Should fix on hot paths |
| **Info** | Pattern applies but code may not be on a hot path | Consider if profiling shows impact |

**Prioritization rules:**

1. If hot-path code is identified, elevate all findings in it to their maximum severity
2. If hot-path context is unknown, report Critical findings unconditionally; report Moderate findings with the note: "Impactful if this code is on a hot path"
3. Never suggest micro-optimizations on code that is clearly not performance-sensitive

**Scale-based severity escalation**: the same pattern across many instances:

- 1-10 instances → base severity
- 11-50 instances → escalate Info to Moderate
- 50+ instances → escalate to Moderate with elevated priority; flag as a codebase-wide systematic issue

Always report exact counts (from scan recipes), not estimates.

### Step 5: Generate Findings

Keep findings compact. Each finding is one short block, grouped by severity (Critical →
Moderate → Info), not by file:

```markdown
#### ID. Title (N instances)
**Impact:** one-line impact statement
**Files:** file1.cs:L1, file2.cs:L2, ... (inline list, not a table)
**Fix:** one-line description of the change (e.g., "Add `StringComparison.Ordinal` parameter")
**Caveat:** only if non-obvious (version requirement, correctness risk)
```

- No before/after code blocks for trivial fixes (a keyword, parameter, or type change): the one-line fix description suffices
- Code blocks only for non-obvious transformations (LINQ chain to foreach, hoisting a closure)
- Merge related findings that share the same fix (all `.ToLower()` calls go in one finding)
- Positive findings as a bullet list, one line each: "Pattern: evidence"

End with a summary table and disclaimer:

```markdown
| Severity | Count | Top Issue |
|----------|-------|-----------|
| Critical | N | ... |
| Moderate | N | ... |
| Info | N | ... |

> These findings are generated and non-deterministic. They may include false positives,
> miss real issues, or suggest changes that are incorrect for your context. Always verify
> with benchmarks and human review before applying changes to production code.
```

## Validation

Before delivering results, verify:

- [ ] All critical patterns were checked (from the reference file or inline recipes)
- [ ] Topic-specific recipes ran only for detected signals
- [ ] Each finding includes a concrete code fix
- [ ] Scan execution checklist is complete (all recipes run)
- [ ] Summary table included at the end

## Common Pitfalls

| Pitfall | Correct Approach |
|---------|-----------------|
| Flagging every `Dictionary` as needing `FrozenDictionary` | Only flag if the dictionary is never mutated after construction |
| Suggesting `Span<T>` in async methods | Use `Memory<T>` in async code; `Span<T>` only in sync hot paths |
| Reporting LINQ outside hot paths | Only flag LINQ in identified hot paths or tight loops; LINQ is fine in infrequently run code. Since .NET 7, LINQ Min/Max/Sum/Average are vectorized: blanket bans on LINQ are misguided |
| Suggesting `ConfigureAwait(false)` in app code | Library code only; not primarily a performance concern |
| Recommending `ValueTask` everywhere | Only hot paths with frequent synchronous completion |
| Flagging `new HttpClient()` in DI services | Check whether `IHttpClientFactory` is already in use |
| Suggesting `[GeneratedRegex]` for dynamic patterns | Only when the pattern string is a compile-time literal |
| Suggesting `CollectionsMarshal.AsSpan` broadly | Only ultra-hot paths with benchmarked evidence; it adds complexity and fragility |
| Suggesting `unsafe` code for micro-optimizations | Never; `Span<T>`, safe `stackalloc`, and `ArrayPool` cover the vast majority of needs |
