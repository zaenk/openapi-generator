# Design: `beanValidationMode` for the JavaSpring generator

**Issue:** [#23751](https://github.com/OpenAPITools/openapi-generator/issues/23751)
**Scope:** JavaSpring generator only (`SpringCodegen` + `modules/openapi-generator/src/main/resources/JavaSpring/`).
**Type:** Additive option with deprecation of `useBeanValidation`.

## Background

When `useBeanValidation=false` was set on the JavaSpring generator, generated code still emitted `jakarta.validation.constraints.NotNull` annotations and imports, causing compilation failures when the Jakarta Validation dependency was absent. The current `useBeanValidation` boolean cannot express "I want only the required-field null checks but not the format constraints" — a common middle-ground need flagged by users.

Two prior commits on branch `fix-16441` partially addressed the bug:

- `316841cee87` — removed unconditional `jakarta.validation.constraints.NotNull` import in `model.mustache`/`pojo.mustache` when `useBeanValidation=false`.
- `6a216ff967e` — replaced `@NotNull` runtime null checks with `Objects.requireNonNull()` in `pojo.mustache` for `required=false` properties when `useBeanValidation=false`.

Those commits are **not** carried into this branch; they will be re-derived from this design as part of the unified change.

An audit of other Java/Kotlin generators (`JavaJaxRS`, `Java`, `java-helidon`, `java-micronaut`, `kotlin-server`, `kotlin-spring`, `kotlin-misk`) confirmed they correctly gate `@NotNull` and jakarta imports inside `{{#useBeanValidation}}`. The bug is **Spring-only**, so the fix is Spring-only.

## Goals

1. Allow users to choose between three validation levels for the JavaSpring generator: no validation, required-field-only validation, and full bean validation.
2. Fix the compile failure that occurs when `useBeanValidation=false` is set without Jakarta Validation on the classpath.
3. Preserve backward compatibility: every existing `useBeanValidation=true|false` invocation produces the same output as before.
4. Make template logic self-documenting about which mode emits which annotation.

## Non-goals

- Changing other generators (JaxRS, Helidon, Micronaut, Kotlin variants). They don't have the bug.
- Removing `useBeanValidation`. It stays for backward compatibility; only its description changes (deprecation note).
- Editorial changes to unrelated templates.

## Architecture

### Two coexisting options

| Option | Type | Default | Source of truth |
|---|---|---|---|
| `useBeanValidation` (existing) | boolean | `true` | Kept; deprecated in CLI description. |
| `beanValidationMode` (new) | enum string: `NONE`, `REQUIRED_ONLY`, `ALL` | unset → resolves to `ALL` | New CLI option in `SpringCodegen`. |

Internally, `SpringCodegen` carries a `BeanValidationMode` enum field (`NONE`, `REQUIRED_ONLY`, `ALL`) populated in `processOpts()`.

### Precedence resolution (in `SpringCodegen.processOpts()`)

| `beanValidationMode` set | `useBeanValidation` set | Resolved mode | Log |
|---|---|---|---|
| yes | no  | as given | none |
| yes | yes | `beanValidationMode` wins | `WARN`: "useBeanValidation is ignored because beanValidationMode is set" |
| no  | yes (`true`)  | `ALL`  | `WARN`: "useBeanValidation is deprecated; prefer beanValidationMode=ALL" |
| no  | yes (`false`) | `NONE` | `WARN`: "useBeanValidation is deprecated; prefer beanValidationMode=NONE" |
| no  | no  | `ALL` (default) | none |

Input parsing for `beanValidationMode`:

- Case-insensitive: `"all"`, `"All"`, `"ALL"` all resolve to `ALL`.
- Invalid value (e.g. `"FOO"`) → fail fast in `processOpts()` with a clear message listing the allowed values.

After resolution, the legacy boolean field `useBeanValidation` is also set to a value consistent with the chosen mode (`true` for `ALL`/`REQUIRED_ONLY`, `false` for `NONE`). This keeps any code outside the JavaSpring templates (e.g. shared base class hooks) coherent.

### Spring HTTP Interface library

`SpringCodegen.java:477-481` currently force-sets `useBeanValidation = false` when `library = SPRING_HTTP_INTERFACE`. The same forcing applies to the new option:

- When the library is `SPRING_HTTP_INTERFACE`, the resolved mode is forced to `NONE`.
- If the user explicitly requested any other mode, log a warning that the value is being overridden.

### Mustache flag exposure

Three boolean flags are written into `additionalProperties` for templates to consume. Mustache lacks string-equality, so booleans are the idiomatic pattern (already used elsewhere, e.g. `useSpringBoot3`).

| Flag | True when |
|---|---|
| `beanValidationModeAll` | resolved mode is `ALL` |
| `beanValidationModeRequiredOnly` | resolved mode is `REQUIRED_ONLY` |
| `beanValidationModeNone` | resolved mode is `NONE` |

The legacy `useBeanValidation` boolean is also still written to `additionalProperties` for any third-party templates (e.g. user overrides via `--template-dir`) that read it, but **JavaSpring's bundled templates no longer reference it directly**. Third-party templates continue to work as before; they just won't see the new `REQUIRED_ONLY` distinction unless they migrate to the new flags.

## Template & codegen changes

### Template flag migration

Every `{{#useBeanValidation}}` / `{{^useBeanValidation}}` block in `modules/openapi-generator/src/main/resources/JavaSpring/` is rewritten to use the new mode flags. Mapping:

| Old | New | Reads as |
|---|---|---|
| `{{#useBeanValidation}}…{{/useBeanValidation}}` | `{{^beanValidationModeNone}}…{{/beanValidationModeNone}}` | "emit when validation is enabled in any form" |
| `{{^useBeanValidation}}…{{/useBeanValidation}}` | `{{#beanValidationModeNone}}…{{/beanValidationModeNone}}` | "we are in NONE mode" |

Inside the validation-on branches, format-constraint annotations (`@Size`, `@Pattern`, `@Email`, `@Min`, `@Max`, `@DecimalMin`, `@DecimalMax`, `@Digits`, `@Past`, `@Future`) are wrapped in a new `{{#beanValidationModeAll}}…{{/beanValidationModeAll}}` so they emit only in `ALL` mode. `@NotNull` and `@Valid` stay in the outer "validation-enabled" branch and therefore emit for both `ALL` and `REQUIRED_ONLY`.

The `Objects.requireNonNull` runtime null-check pattern from commit `6a216ff967e` is re-introduced inside `{{#beanValidationModeNone}}` in `pojo.mustache` for both `required=true` and `required=false` properties (the original commit only addressed `required=false`; `NONE` mode now covers both, since there is no `@NotNull` to enforce required-ness either).

### Files touched in `JavaSpring/`

Templates (mode-flag rename + format-constraint gating):

- `api.mustache`
- `apiController.mustache`
- `apiDelegate.mustache`
- `beanValidation.mustache`
- `beanValidationCore.mustache` *(format-constraint gating happens here)*
- `beanValidationBodyParams.mustache` *(format-constraint gating)*
- `beanValidationPathParams.mustache` *(format-constraint gating)*
- `beanValidationQueryParams.mustache` *(format-constraint gating)*
- `bodyParams.mustache`
- `cookieParams.mustache`
- `formParams.mustache`
- `headerParams.mustache`
- `lombokAnnotation.mustache`
- `model.mustache`
- `nullableDataTypeBeanValidation.mustache`
- `optionalDataType.mustache`
- `pathParams.mustache`
- `pojo.mustache` *(also re-introduces `Objects.requireNonNull` for `NONE` mode)*
- `queryParams.mustache`
- `libraries/spring-boot/pom.mustache`
- `libraries/spring-boot/pom-sb3.mustache`
- `libraries/spring-boot/pom-sb4.mustache`
- `libraries/spring-cloud/pom.mustache`
- `libraries/spring-cloud/pom-sb3.mustache`
- `libraries/spring-cloud/pom-sb4.mustache`

Imports of `jakarta.validation.*` stay gated by the outer "validation-enabled" branch (now `{{^beanValidationModeNone}}`). No granular per-annotation import pruning — if the dependency is on the classpath, an unused import is harmless.

### `SpringCodegen.java` logic changes

| Concern | Location | Change |
|---|---|---|
| Field & enum | new in `SpringCodegen` | Add `BeanValidationMode` enum, `beanValidationMode` field. |
| CLI option registration | near line 278 (next to `USE_BEANVALIDATION`) | Register `beanValidationMode` as a string option with allowed values; update `useBeanValidation` description with deprecation note. |
| `processOpts()` | near line 537 | Resolve precedence (table above), validate input, set the `BEAN_VALIDATION_MODE` constant key, write the three mustache flags into `additionalProperties`, keep `useBeanValidation` boolean field consistent. |
| Spring HTTP Interface forcing | lines 477-481 | Extend forcing to `beanValidationMode=NONE` plus warning if user requested otherwise. |
| `generateSortValidation` gate | line 847 | Change `&& useBeanValidation` → `&& beanValidationModeAll` (these are format constraints — `@Min`/`@Max` on Pageable params). |
| `generatePageableConstraintValidation` gate | lines 865, 1270, 1279 | Same change as above. |

### Constants

Add `String BEAN_VALIDATION_MODE = "beanValidationMode"` either to `SpringCodegen` (private) or to `BeanValidationFeatures` if a follow-up PR could plausibly extend the option to other generators. **Decision**: put it on `SpringCodegen` for now, since the issue and design are Spring-only. Promote to `BeanValidationFeatures` in a future PR if/when other generators adopt it.

## Behavior matrix

| Scenario | `ALL` | `REQUIRED_ONLY` | `NONE` |
|---|---|---|---|
| `@NotNull` on required fields | yes | yes | no |
| `@Valid` cascade on nested objects | yes | yes | no |
| `@Validated` on controllers/APIs | yes | yes | no |
| `@Size`, `@Pattern`, `@Email`, etc. | yes | no | no |
| `@Min`, `@Max`, `@DecimalMin`, etc. | yes | no | no |
| `@Past`, `@Future`, `@Digits` | yes | no | no |
| `Objects.requireNonNull` runtime checks | no | no | yes |
| `jakarta.validation.*` imports | yes | yes | no |
| `spring-boot-starter-validation` dependency in pom | yes | yes | no |
| Pageable/Sort `@Min`/`@Max` constraints | yes (when enabled) | no | no |
| `javax` vs `jakarta` namespace | follows `useJakartaEe` | follows `useJakartaEe` | n/a |

## Error handling

| Input | Behavior |
|---|---|
| `beanValidationMode="REQUIRED_ONLY"` | accepted |
| `beanValidationMode="required_only"` | accepted (case-insensitive) |
| `beanValidationMode="REQUIRED-ONLY"` (hyphen) | rejected with clear message |
| `beanValidationMode=""` | treated as unset |
| `beanValidationMode="FOO"` | rejected with clear message listing `NONE`, `REQUIRED_ONLY`, `ALL` |
| `beanValidationMode=ALL` + `useBeanValidation=false` | resolves to `ALL`, warning logged |
| `library=spring-http-interface` + `beanValidationMode=ALL` | resolves to `NONE`, warning logged |

## Testing

### Existing tests

All `useBeanValidation=true` / `useBeanValidation=false` test methods in `SpringCodegenTest.java` (~13 direct test methods + ~23 setup uses) are kept unchanged. They serve as the regression net for the boolean compat path. They must continue to pass without modification.

### New tests in `SpringCodegenTest.java`

| Test | Verifies |
|---|---|
| `beanValidationMode_all_emitsFullValidation` | `mode=ALL` produces today's `useBeanValidation=true` output: `@NotNull`, `@Size`, `@Pattern`, `@Validated`, jakarta dep in pom. |
| `beanValidationMode_requiredOnly_emitsOnlyNotNull` | `mode=REQUIRED_ONLY`: `@NotNull` + `@Valid` + `@Validated` + jakarta dep present; `@Size`/`@Pattern`/`@Email`/`@Min`/`@Max`/`@DecimalMin`/`@DecimalMax`/`@Digits`/`@Past`/`@Future` absent. |
| `beanValidationMode_requiredOnly_pageableSortConstraintsAbsent` | `mode=REQUIRED_ONLY` + `generateSortValidation=true` + `generatePageableConstraintValidation=true` → no `@Min`/`@Max` on Pageable/Sort params. |
| `beanValidationMode_none_emitsNoValidation` | `mode=NONE`: no jakarta imports/annotations, no validation dep in pom; `Objects.requireNonNull` present in setters/constructors. |
| `beanValidationMode_caseInsensitive` | `"all"`, `"All"`, `"ALL"` all resolve to `ALL`; same for `REQUIRED_ONLY` and `NONE`. |
| `beanValidationMode_invalidValueFails` | `"INVALID"` produces a clear error from `processOpts()`, not a downstream NPE. |
| `beanValidationMode_takesPrecedenceOverUseBeanValidation` | Both `useBeanValidation=true` and `beanValidationMode=NONE` → resolved `NONE`; warning logged (asserted via log capture). |
| `useBeanValidationDeprecationWarning` | Only `useBeanValidation` set → still works, deprecation log emitted suggesting `beanValidationMode`. |
| `springHttpInterface_forcesBeanValidationModeNone` | `library=SPRING_HTTP_INTERFACE` + `beanValidationMode=ALL` → resolved `NONE`; warning logged. |

Log-content assertions use a Logback `ListAppender` (or equivalent) attached to the `SpringCodegen` logger. If the test class doesn't already do this for other tests, the helper is added once.

### Test fixtures

A small Spring sample yaml is added (or an existing fixture reused) that contains:

- One model with both required fields and format-constrained fields (`@Size`, `@Pattern`).
- One nested object reference (to exercise `@Valid` cascade).
- One Pageable endpoint (to exercise `generateSortValidation` / `generatePageableConstraintValidation`).

Concrete fixture choice is finalized during plan-writing.

### Sample regeneration

Run `bin/utils/ensure-up-to-date` after implementation. Expected diff: zero changes for any existing config (since they all pin `useBeanValidation` and the boolean→mode mapping is identity). **No new sample config is added for `beanValidationMode`** — keeping it out of `samples/` avoids bloating the regression suite. We can revisit if reviewers ask for one.

### Manual verification gates

Before claiming the work complete:

1. `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest` passes.
2. `./bin/utils/ensure-up-to-date` produces no unexpected diff.
3. Generate a tiny Spring project for each of the three modes and confirm the output **compiles**. The `mode=NONE` case is the original bug — verify it really compiles without `jakarta.validation` on the classpath.

## Documentation

`docs/generators/spring.md` is auto-generated from CLI option metadata. It picks up the new option and the updated description on `useBeanValidation` automatically — no hand edits needed.

CLI descriptions:

- `useBeanValidation`: `"Use BeanValidation API annotations. Deprecated: prefer beanValidationMode. If both are set, beanValidationMode wins."`
- `beanValidationMode`: `"Bean validation level. NONE: no jakarta.validation annotations. REQUIRED_ONLY: @NotNull on required fields only (plus @Valid cascade and @Validated). ALL: full bean validation. Default: ALL. Takes precedence over useBeanValidation when both are set."`

## Migration / release notes

To be included in the PR body:

| Old | New equivalent | Behavior change? |
|---|---|---|
| `useBeanValidation=true` | `beanValidationMode=ALL` | None. Deprecation warning logged. |
| `useBeanValidation=false` | `beanValidationMode=NONE` | None. Deprecation warning logged. |
| (no equivalent) | `beanValidationMode=REQUIRED_ONLY` | New mode. |

## Out of scope / follow-ups

- Promoting `beanValidationMode` to other Java/Kotlin generators (none have the bug; not driven by user demand yet).
- Removing the legacy `useBeanValidation` option (a future major-version change).
- Hoisting the `BEAN_VALIDATION_MODE` constant to `BeanValidationFeatures` (do when a second generator adopts it).
