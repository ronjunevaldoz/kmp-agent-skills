# Branching & Control-Flow Complexity

Part of `kmp-code-quality`. Load this file when working on: branching complexity, nested `if / else`, or Detekt complexity findings.

---

Enabling Detekt's complexity rules catches tangled control flow, but fixing a finding by adding
`@Suppress` or slicing a function horizontally into forwarding wrappers (`step1`/`step2`) only
hides the smell. Flatten the control flow with the five patterns below instead.

## Detekt Complexity Ceilings and Fixes

| Detekt rule | Typical limit | What usually trips it | Structural fix |
|---|---|---|---|
| `ComplexCondition` | 3 boolean clauses | Mixing null checks, range checks, and domain rules in one `if` | Extract a named predicate `val` or pure helper |
| `CyclomaticComplexMethod` | 14–15 | Multi-branch dispatch, numeric range chains, or `?.` / `?:` inside DSL lambdas | Rich `enum` / `Map` lookup table, or split builders by domain concern |
| `NestedBlockDepth` | 4 | Nested `if` / `for` / `when` blocks | Guard clauses (early returns) + expression `when` |
| `ReturnCount` | 2 | Scattered early returns for each precondition | Combine guard predicates or return a `when` expression |
| `TooManyFunctions` | 15 per file/class/object | Accumulating unrelated helpers on one god-object | Split by role or domain concern |
| `LongMethod` | 60 lines | Inline branch bodies inside one dispatcher | Extract cohesive domain helpers or a lookup table |
| `LongParameterList` | 6 fn / 7 ctor params | Loose primitive flags or derived booleans on an enum constructor | Parameter Object (see `detekt-setup.md`) or derived properties on an `enum` |

## 1. Put tier and state rules on a rich `enum` or `sealed` type

When multiple files check the same numeric ranges or tier flags (`code < 16`, `code >= 24`,
`tier == 3 || tier == 4`), duplicating those checks invites off-by-one bugs and grows cyclomatic
complexity everywhere. Put the rules once on an `enum` (when every variant shares the same
column shape) or a `sealed` hierarchy (when variants carry different payloads — see
`references/kotlin-library-pattern-choices.md`):

```kotlin
// ❌ numeric range checks duplicated across billing, UI, and quota callers
val maxSeats = if (planCode < 10) 5 else if (planCode < 20) 25 else 100
val hasSla = planCode >= 20
val hasAuditLog = planCode >= 20

// ✓ rules live once on a rich enum; correlated flags are derived properties so
// the primary constructor stays under Detekt's LongParameterList limit (7)
enum class PlanTier(
    val codeRange: IntRange,
    val maxSeats: Int,
    val badgeSuffix: String = "",
    val enterprise: Boolean = false,
    val selfServeBilling: Boolean = true,
) {
    Free(0..9, maxSeats = 5),
    Team(10..19, maxSeats = 25, badgeSuffix = "Pro"),
    Business(20..29, maxSeats = 100, badgeSuffix = "Biz", enterprise = true, selfServeBilling = false),
    Enterprise(30..39, maxSeats = 1000, badgeSuffix = "Ent", enterprise = true, selfServeBilling = false);

    val hasSla: Boolean get() = enterprise
    val hasAuditLog: Boolean get() = enterprise

    companion object {
        fun of(code: Int?): PlanTier =
            if (code == null) Free else entries.firstOrNull { code in it.codeRange } ?: Free
    }
}

// Callers read properties instead of branching on raw numbers:
val tier = PlanTier.of(account.planCode)
val seats = tier.maxSeats
if (tier.hasSla) attachSlaHeader(request)
```

If Detekt's `MagicNumber` rule is enabled, set `ignoreEnums: true` so domain tables on enums do
not require redundant boilerplate constants for each column.

## 2. Replace `if / else if` chains with `Map` lookup tables

When branches differ only by data (aliases, caps, labels, icon keys) or dispatch to uniform
handlers, move them into a constant or lazy O(1) `Map`:

```kotlin
// ❌ linear if/else-if chain grows cyclomatic complexity with every new alias
fun canonicalRegion(raw: String): String =
    if (raw == "us-e1") "us-east"
    else if (raw == "us-w2") "us-west"
    else if (raw == "eu-c1") "eu-central"
    else raw

// ✓ O(1) table lookup; constant complexity regardless of entry count
private val REGION_ALIASES = mapOf(
    "us-e1" to "us-east",
    "us-w2" to "us-west",
    "eu-c1" to "eu-central",
)

fun canonicalRegion(raw: String): String = REGION_ALIASES[raw] ?: raw
```

The same pattern works for uniform command/action dispatch (`Map<String, (Context, Payload) -> Unit>`)
when each branch shares one signature.

## 3. Extract named predicates to stay under `ComplexCondition` and `ReturnCount`

Split compound conditions with more than 3 clauses into descriptive local `val`s or pure
predicate helpers, and collapse multiple early returns into one guard when possible:

```kotlin
// ❌ 4 clauses trip ComplexCondition; scattered guards trip ReturnCount (> 2)
fun grantMilestone(account: Account, level: Int, catalog: RewardCatalog?) {
    if (catalog == null) return
    if (level !in MILESTONE_LEVELS) return
    val tierCode = account.tierCode
    if (tierCode == null || !isEligibleTier(tierCode)) return
    applyMilestone(account, catalog)
}

// ✓ named predicate keeps the guard readable, <= 3 clauses, and 1 early return
fun grantMilestone(account: Account, level: Int, catalog: RewardCatalog?) {
    val eligibleTier = PlanTier.of(account.tierCode).enterprise
    if (catalog == null || level !in MILESTONE_LEVELS || !eligibleTier) return
    applyMilestone(account, catalog)
}
```

## 4. Use guard clauses and compiler-checked exhaustive `when`

- Return early on invalid or no-op inputs so the main body stays at nesting depth 1–2.
- Prefer expression-style `when` over nested `if / else if`.
- When switching on an `enum` or `sealed` type, **omit `else`** so the Kotlin compiler flags
  every switch site the moment a new tier or state is added:

```kotlin
fun nextUpgradeTier(tier: PlanTier): PlanTier? = when (tier) {
    PlanTier.Free -> PlanTier.Team
    PlanTier.Team -> PlanTier.Business
    PlanTier.Business -> PlanTier.Enterprise
    PlanTier.Enterprise -> null
}
```

## 5. Split DSL builders and installers by domain concern

In Kotlin, **every `?.`, `?:`, `&&`, `||`, and `if` inside trailing or inline lambdas counts
toward the enclosing function's `CyclomaticComplexMethod` score**. A route table, script engine,
or event registrar that installs 15 handlers in one function will trip `CyclomaticComplexMethod`
even when each lambda is a one-liner.

Split cohesive groups of registrations into small file-private extensions on the builder:

```kotlin
// ❌ one 40-line installer with 15 lambdas using `?.` trips CyclomaticComplexMethod
fun installHandlers(builder: RouterBuilder) {
    builder
        .on("login") { ctx -> ctx.session?.let(::handleLogin) }
        .on("logout") { ctx -> ctx.session?.let(::handleLogout) }
        // ...13 more handlers in the same enclosing function
}

// ✓ grouped by domain concern — each installer stays small and focused
fun installHandlers(builder: RouterBuilder) {
    builder
        .installAuthHandlers()
        .installBillingHandlers()
        .installQuotaHandlers()
}

private fun RouterBuilder.installAuthHandlers(): RouterBuilder =
    on("login") { ctx -> ctx.session?.let(::handleLogin) }
        .on("logout") { ctx -> ctx.session?.let(::handleLogout) }
```

## When not to flatten

Serialized data, generated parsers, or imported rule scripts that mirror an external spec 1:1
(for example, declarative JSON condition trees) should stay faithful to their source data. Apply
these patterns to the hand-written Kotlin runtime that evaluates them.

## Common Anti-Patterns

- **Adding `@Suppress("CyclomaticComplexMethod")` or `@Suppress("ComplexCondition")`** to silence
  a real branch-explosion finding instead of extracting a table, enum, or cohesive helper.
- **Horizontal forwarding splits (`processPart1` / `processPart2`)** just to dodge `LongMethod` or
  `CyclomaticComplexMethod` while leaving the same tangled branching intact.
- **Adding an `else ->` branch on an `enum` or `sealed` `when`** — hides missing cases at compile
  time when a new variant is introduced.
- **Stuffing 8+ raw booleans into an `enum` primary constructor** — trips `LongParameterList`
  (`allowedConstructorParameters: 7`); group correlated traits into a primary property and expose
  the rest as computed getters (`val hasSla get() = enterprise`).
