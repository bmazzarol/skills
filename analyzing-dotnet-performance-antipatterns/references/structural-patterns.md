# Structural Patterns


Patterns detected by the **absence** of a keyword or interface. These require codebase-wide counting scans, not single-file matching.

### Seal Classes for Devirtualization
🟡 **DO** seal all leaf classes (those not subclassed): internal visibility only, without explicit approval for public/protected API types | .NET Core 3.0+

Sealing lets the JIT devirtualize/inline virtual calls and use pointer comparison for type checks. Every non-abstract, non-static class that is not subclassed should be sealed.

**Detection:** This is an absence pattern: count unique class **identities** (not matching lines: `partial` parts of one class must count once, and `sealed partial class` is sealed). Scan for classes that are NOT sealed:

```bash
# Count unique unsealed (non-abstract, non-static) class identities.
# grep -o prints the declaration head (modifiers + name + generic args),
# so parts of one partial class dedupe to a single identity; lines with
# sealed/abstract/static are excluded.
grep -rhoE --include='*.cs' '((public|internal|private|protected|file|sealed|abstract|static|partial|readonly|unsafe|ref|new)\s+)*class[[:space:]]+[A-Za-z_@][A-Za-z0-9_]*(<[^>:;]+>)?' --exclude-dir=bin --exclude-dir=obj . \
  | grep -vE '\b(sealed|abstract|static)\b' | sort -u | wc -l

# Count unique sealed class identities, including `sealed partial class`
# (verify the inverse)
grep -rhoE --include='*.cs' '((public|internal|private|protected|file|sealed|abstract|static|partial|readonly|unsafe|ref|new)\s+)*class[[:space:]]+[A-Za-z_@][A-Za-z0-9_]*(<[^>:;]+>)?' --exclude-dir=bin --exclude-dir=obj . \
  | grep -E '\bsealed\b' | sort -u | wc -l
```

**Exclusions:**

- **Do not seal classes that are subclassed elsewhere in the codebase.** Identifying base classes requires manual review: grep for `: ClassName` patterns and cross-reference, but expect false positives from interface implementations and generic constraints.
- **Do not auto-seal existing `public`/`protected` API types.** A repository-wide subclass search cannot see downstream NuGet consumers, which may derive from these types elsewhere: sealing them breaks those consumers even when every repository test passes. Exclude `public`/`protected` types from automatic sealing and require explicit breaking-change approval (with a change log entry) before sealing one. Only `internal`/`private`/`file` types may be sealed automatically after the repository subclass check.

❌
```csharp
internal class MyHandler : Base
{ public override int Run() => 42; }
```
✅
```csharp
internal sealed class MyHandler : Base
{ public override int Run() => 42; }
```

**Impact: Virtual calls up to 500x faster; type checks ~25x faster. Severity scales with count.**

**Scale-based severity:**
- 1-10 unsealed leaf classes → ℹ️ Info
- 11-50 unsealed leaf classes → 🟡 Moderate
- 50+ unsealed leaf classes → 🟡 Moderate (elevated priority)
