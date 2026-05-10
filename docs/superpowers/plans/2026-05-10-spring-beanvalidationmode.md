# Spring `beanValidationMode` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `beanValidationMode` (NONE | REQUIRED_ONLY | ALL) option to the JavaSpring generator that supersedes the boolean `useBeanValidation`, fixing issue #23751.

**Architecture:** New CLI option resolved in `SpringCodegen.processOpts()`; templates read three new mustache boolean flags (`beanValidationModeNone/RequiredOnly/All`) instead of `useBeanValidation`. Legacy `useBeanValidation` is kept for backward compatibility (mapped to `ALL`/`NONE` with a deprecation warning).

**Tech Stack:** Java 11+, Mustache templates, Maven, JUnit 5.

**Test scope (intentional):** This plan deliberately **does not add new tests** for `beanValidationMode`. The issue (#23751) proposes a breaking change that is not yet accepted by maintainers, and adding tests now risks wasted effort if the design is rejected. Existing `useBeanValidation` tests in `SpringCodegenTest.java` MUST continue to pass — they are the regression net for the boolean compat path. Tests for the new modes are tracked as a follow-up to be added once the design is accepted upstream. The full test design is documented in the spec at `docs/superpowers/specs/2026-05-10-spring-beanvalidationmode-design.md`.

**Reference spec:** `docs/superpowers/specs/2026-05-10-spring-beanvalidationmode-design.md`

---

## File Structure

### Files to create

- `modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java` — *(no new file; modified)*

### Files to modify (Java)

- `modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java`
  - Add `BeanValidationMode` enum (private nested or top-level inside the class).
  - Add `BEAN_VALIDATION_MODE` constant.
  - Add `beanValidationMode` field + getter/setter.
  - Register new CLI option; update `useBeanValidation` description.
  - Implement precedence resolution + warning logs in `processOpts()`.
  - Extend Spring HTTP Interface forcing.
  - Flip the four `useBeanValidation` checks (lines 847, 865, 1270, 1279) to the resolved mode.
  - Update two CLI option description strings (lines 371, 377) that mention `useBeanValidation=true`.

### Files to modify (templates)

Twenty-one JavaSpring templates plus six pom files (mechanical rename + format-constraint gating). Listed once here; each task references the relevant subset.

Templates with `useBeanValidation` references (rename-only or rename + minor edit):
- `modules/openapi-generator/src/main/resources/JavaSpring/api.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/apiController.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/apiDelegate.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache` *(plus format-constraint gating)*
- `modules/openapi-generator/src/main/resources/JavaSpring/bodyParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/cookieParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/formParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/headerParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/lombokAnnotation.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/model.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/nullableDataTypeBeanValidation.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/optionalDataType.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/pathParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/pojo.mustache` *(rename + add `Objects.requireNonNull` in `NONE`-mode branch)*
- `modules/openapi-generator/src/main/resources/JavaSpring/queryParams.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-boot/pom.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-boot/pom-sb3.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-boot/pom-sb4.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-cloud/pom.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-cloud/pom-sb3.mustache`
- `modules/openapi-generator/src/main/resources/JavaSpring/libraries/spring-cloud/pom-sb4.mustache`

Templates without `useBeanValidation` references (no change): `beanValidation.mustache`, `beanValidationBodyParams.mustache`, `beanValidationPathParams.mustache`, `beanValidationQueryParams.mustache`. These partials emit `@NotNull` and `@Valid` unconditionally, but their callers wrap the inclusion in `{{#useBeanValidation}}…{{/useBeanValidation}}` — after the rename, those callers become `{{^beanValidationModeNone}}…{{/beanValidationModeNone}}`, which keeps the same behavior for both `ALL` and `REQUIRED_ONLY`.

### Sample regeneration

After Java + template changes, regenerate Spring samples to confirm the boolean→mode mapping is identity (no diff for any existing config):

- `bin/configs/*spring*.yaml` — script invocations under `bin/configs/`
- `samples/server/petstore/spring*` and `samples/client/petstore/spring*` and `samples/openapi3/server/petstore/springboot*` etc. — output trees

Specific regeneration commands are in Task 6.

---

## Mustache rename mapping (used in Tasks 3 and 4)

The mechanical rewrite is identical everywhere `useBeanValidation` appears:

| Old | New |
|---|---|
| `{{#useBeanValidation}}` | `{{^beanValidationModeNone}}` |
| `{{/useBeanValidation}}` (closing the above) | `{{/beanValidationModeNone}}` |
| `{{^useBeanValidation}}` | `{{#beanValidationModeNone}}` |
| `{{/useBeanValidation}}` (closing the above) | `{{/beanValidationModeNone}}` |

Closing-tag rewrites depend on which opening tag they pair with — in Mustache, the *closing* tag's content matches the opening tag's content. So all `{{/useBeanValidation}}` close tags become `{{/beanValidationModeNone}}` regardless of whether they pair with `{{#useBeanValidation}}` or `{{^useBeanValidation}}`. (Both opening forms now use the same name.)

Plus one new wrapper added inside `beanValidationCore.mustache` body (Task 4):

```mustache
{{#beanValidationModeAll}}
…existing format-constraint annotations…
{{/beanValidationModeAll}}
```

---

## Task 1: Add `BeanValidationMode` enum + constant + field in `SpringCodegen`

**Files:**
- Modify: `modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java`

This task only adds the *plumbing* (enum, constant, field, getter/setter, mustache flag keys). CLI registration and `processOpts()` resolution come in Task 2.

- [ ] **Step 1: Locate the imports section and the `USE_BEANVALIDATION` constant**

Run: `grep -n "USE_BEANVALIDATION\b\|^import " /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java | head -10`

Note the line numbers. `USE_BEANVALIDATION` is imported from `org.openapitools.codegen.languages.features.BeanValidationFeatures.USE_BEANVALIDATION` (verified by inspecting imports). `useBeanValidation` is declared in the parent `AbstractJavaCodegen` and set to `true` for Spring at line 226.

- [ ] **Step 2: Add the `BEAN_VALIDATION_MODE` constant and three mustache-flag keys**

Add at the top of the `SpringCodegen` class (right after the existing `USE_BEANVALIDATION`-style constants — search for `public static final String USE_TAGS` to find the cluster). Insert above or below the cluster so existing constants are not displaced:

```java
public static final String BEAN_VALIDATION_MODE = "beanValidationMode";
public static final String BEAN_VALIDATION_MODE_NONE_KEY = "beanValidationModeNone";
public static final String BEAN_VALIDATION_MODE_REQUIRED_ONLY_KEY = "beanValidationModeRequiredOnly";
public static final String BEAN_VALIDATION_MODE_ALL_KEY = "beanValidationModeAll";
```

- [ ] **Step 3: Add the `BeanValidationMode` enum as a nested type at the bottom of the class (inside the closing brace of `SpringCodegen`)**

```java
public enum BeanValidationMode {
    NONE,
    REQUIRED_ONLY,
    ALL;

    /**
     * Parse a user-provided value (case-insensitive) into a BeanValidationMode.
     *
     * @param raw the raw string from CLI/additionalProperties; may be null/empty
     * @return the parsed mode, or null if {@code raw} is null/empty (caller treats as "unset")
     * @throws IllegalArgumentException if {@code raw} is non-empty and not one of the allowed values
     */
    public static BeanValidationMode parse(String raw) {
        if (raw == null) {
            return null;
        }
        String trimmed = raw.trim();
        if (trimmed.isEmpty()) {
            return null;
        }
        try {
            return BeanValidationMode.valueOf(trimmed.toUpperCase(java.util.Locale.ROOT));
        } catch (IllegalArgumentException ex) {
            throw new IllegalArgumentException(
                "Invalid value for " + BEAN_VALIDATION_MODE + ": '" + raw
                    + "'. Allowed values: NONE, REQUIRED_ONLY, ALL.");
        }
    }
}
```

- [ ] **Step 4: Add the `beanValidationMode` field and getter/setter**

Add right next to existing field declarations near line 226 (after `useBeanValidation = true;` is set). The field declaration goes with the other `protected` fields earlier in the class — search for `protected boolean useTags`. Add immediately after:

```java
@Getter
protected BeanValidationMode beanValidationMode;
```

(`@Setter` is intentionally omitted because `setBeanValidationMode` does extra work — set both the enum field and the mustache flags. We define the setter manually in Step 5.)

- [ ] **Step 5: Add the manual setter that also writes the mustache flags**

Add this method anywhere in the class (a sensible location is right above `processOpts()`):

```java
/**
 * Set the resolved bean validation mode and propagate it into mustache flags.
 * Also keeps the legacy {@code useBeanValidation} boolean field consistent
 * (true for ALL/REQUIRED_ONLY, false for NONE).
 */
public void setBeanValidationMode(BeanValidationMode mode) {
    this.beanValidationMode = mode;
    boolean isNone = mode == BeanValidationMode.NONE;
    boolean isRequiredOnly = mode == BeanValidationMode.REQUIRED_ONLY;
    boolean isAll = mode == BeanValidationMode.ALL;
    additionalProperties.put(BEAN_VALIDATION_MODE_NONE_KEY, isNone);
    additionalProperties.put(BEAN_VALIDATION_MODE_REQUIRED_ONLY_KEY, isRequiredOnly);
    additionalProperties.put(BEAN_VALIDATION_MODE_ALL_KEY, isAll);
    additionalProperties.put(BEAN_VALIDATION_MODE, mode.name());
    // Keep legacy boolean field consistent
    this.useBeanValidation = !isNone;
    additionalProperties.put(USE_BEANVALIDATION, this.useBeanValidation);
}
```

- [ ] **Step 6: Compile to confirm no syntax errors**

Run: `./mvnw -pl modules/openapi-generator -am compile -q -DskipTests`
Expected: BUILD SUCCESS.

- [ ] **Step 7: Commit**

```bash
git add modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java
git commit -m "feat(spring): add BeanValidationMode enum and mustache flag keys (#23751)

Adds the BEAN_VALIDATION_MODE constant, three mustache flag keys, the
BeanValidationMode enum (NONE / REQUIRED_ONLY / ALL), and a setter that
propagates the resolved mode into additionalProperties for templates.

CLI registration and precedence resolution land in a follow-up commit."
```

---

## Task 2: Register the CLI option and resolve precedence in `processOpts()`

**Files:**
- Modify: `modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java`

- [ ] **Step 1: Update the existing `USE_BEANVALIDATION` CLI option description and add the new `BEAN_VALIDATION_MODE` option**

Find `cliOptions ... .add(CliOption.newBoolean(USE_BEANVALIDATION, "Use BeanValidation API annotations", useBeanValidation));` near line 278. Replace with:

```java
cliOptions.add(CliOption.newBoolean(USE_BEANVALIDATION,
        "Use BeanValidation API annotations. Deprecated: prefer "
                + BEAN_VALIDATION_MODE
                + ". If both are set, " + BEAN_VALIDATION_MODE + " wins.",
        useBeanValidation));
cliOptions.add(new CliOption(BEAN_VALIDATION_MODE,
        "Bean validation level. NONE: no jakarta.validation annotations. "
                + "REQUIRED_ONLY: @NotNull on required fields only (plus @Valid cascade and @Validated). "
                + "ALL: full bean validation. Default: ALL. "
                + "Takes precedence over " + USE_BEANVALIDATION + " when both are set."));
```

- [ ] **Step 2: Update the two existing description strings that mention `useBeanValidation=true`**

Lines 371 and 377 currently contain `"Requires useBeanValidation=true and library=spring-boot."` Replace each with:

```java
"Requires " + BEAN_VALIDATION_MODE + "=ALL (or " + USE_BEANVALIDATION + "=true) and library=spring-boot."
```

(Use `Edit` with `replace_all=true` since the same string appears twice.)

- [ ] **Step 3: Resolve precedence in `processOpts()` immediately after the existing `convertPropertyToBooleanAndWriteBack(USE_BEANVALIDATION, …)` call (line 537)**

After line 537 (`convertPropertyToBooleanAndWriteBack(USE_BEANVALIDATION, this::setUseBeanValidation);`), insert the precedence-resolution block:

```java
// Resolve beanValidationMode (precedence: explicit beanValidationMode > useBeanValidation > default ALL).
// When both are set, beanValidationMode wins and we warn.
final boolean useBeanValidationExplicit = additionalProperties.containsKey(USE_BEANVALIDATION);
final boolean beanValidationModeExplicit = additionalProperties.containsKey(BEAN_VALIDATION_MODE);

BeanValidationMode resolvedMode;
if (beanValidationModeExplicit) {
    resolvedMode = BeanValidationMode.parse(String.valueOf(additionalProperties.get(BEAN_VALIDATION_MODE)));
    if (resolvedMode == null) {
        // empty string → treat as unset
        resolvedMode = useBeanValidationExplicit
                ? (this.useBeanValidation ? BeanValidationMode.ALL : BeanValidationMode.NONE)
                : BeanValidationMode.ALL;
    } else if (useBeanValidationExplicit) {
        LOGGER.warn("{} is ignored because {} is set to {}.",
                USE_BEANVALIDATION, BEAN_VALIDATION_MODE, resolvedMode);
    }
} else if (useBeanValidationExplicit) {
    resolvedMode = this.useBeanValidation ? BeanValidationMode.ALL : BeanValidationMode.NONE;
    LOGGER.warn("{} is deprecated; prefer {}={}.",
            USE_BEANVALIDATION, BEAN_VALIDATION_MODE, resolvedMode);
} else {
    resolvedMode = BeanValidationMode.ALL;
}
setBeanValidationMode(resolvedMode);
```

- [ ] **Step 4: Update the Spring HTTP Interface forcing block (lines 469-491)**

Find the `if (SPRING_HTTP_INTERFACE.equals(library))` branch. Today it sets `useBeanValidation = false` and writes `additionalProperties.put(USE_BEANVALIDATION, useBeanValidation)`. Extend it to also force the new mode and warn if the user requested otherwise:

After the existing `useBeanValidation = false;` line (currently line 477), add:

```java
// Spring HTTP Interface forces NONE; warn if the user explicitly requested another mode.
if (additionalProperties.containsKey(BEAN_VALIDATION_MODE)) {
    String requested = String.valueOf(additionalProperties.get(BEAN_VALIDATION_MODE));
    BeanValidationMode requestedMode;
    try {
        requestedMode = BeanValidationMode.parse(requested);
    } catch (IllegalArgumentException ignored) {
        requestedMode = null;
    }
    if (requestedMode != null && requestedMode != BeanValidationMode.NONE) {
        LOGGER.warn("Spring HTTP Interface forces {}=NONE; ignoring requested value '{}'.",
                BEAN_VALIDATION_MODE, requested);
    }
}
setBeanValidationMode(BeanValidationMode.NONE);
```

After this insertion, **remove** the now-redundant `additionalProperties.put(USE_BEANVALIDATION, useBeanValidation);` line (line 481) — `setBeanValidationMode(NONE)` already writes `useBeanValidation = false` and updates additionalProperties. The `useBeanValidation = false;` line above it can stay (it's harmless and self-documenting; `setBeanValidationMode` overwrites it consistently).

Update the existing `LOGGER.warn(...)` message at line 490-491 to reflect the additional knob:

```java
LOGGER.warn("For Spring HTTP Interface following options are disabled: documentProvider, annotationLibrary, useBeanValidation, beanValidationMode (forced to NONE), performBeanValidation. "
        + "useJakartaEe defaulted to 'true'");
```

- [ ] **Step 5: Flip the four `useBeanValidation` checks at lines 847, 865, 1270, 1279 to the resolved mode**

These gate the emission of Pageable/Sort `@Min`/`@Max` constraints, which are *format constraints* and therefore must follow the `ALL`-only rule.

For each line, replace `&& useBeanValidation` with `&& beanValidationMode == BeanValidationMode.ALL`. Concrete:

Line 847: `if (SPRING_BOOT.equals(library) && generateSortValidation && useBeanValidation) {`
→ `if (SPRING_BOOT.equals(library) && generateSortValidation && beanValidationMode == BeanValidationMode.ALL) {`

Line 865: same pattern with `generatePageableConstraintValidation`.

Line 1270: `if (generatePageableConstraintValidation && useBeanValidation && pageableConstraintsRegistry.containsKey(codegenOperation.operationId)) {`
→ `if (generatePageableConstraintValidation && beanValidationMode == BeanValidationMode.ALL && pageableConstraintsRegistry.containsKey(codegenOperation.operationId)) {`

Line 1279: same pattern with `generateSortValidation` / `sortValidationEnums`.

- [ ] **Step 6: Compile**

Run: `./mvnw -pl modules/openapi-generator -am compile -q -DskipTests`
Expected: BUILD SUCCESS.

- [ ] **Step 7: Run existing `SpringCodegenTest` to confirm the boolean compat path is unbroken**

Run: `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest -q`
Expected: BUILD SUCCESS (all existing tests pass). Templates haven't been changed yet, so any tests that assert on `additionalProperties` keys for `useBeanValidation`/`USE_BEANVALIDATION` continue to work, since `setBeanValidationMode` keeps both consistent.

If any test fails, **stop and investigate**. Likely root cause: a test that explicitly sets `additionalProperties.put(USE_BEANVALIDATION, false)` and then asserts something Spring-HTTP-Interface-related, or a test that reads the old description string. Read the failure carefully before patching.

- [ ] **Step 8: Commit**

```bash
git add modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/SpringCodegen.java
git commit -m "feat(spring): register beanValidationMode CLI option and resolve precedence (#23751)

- Adds beanValidationMode CLI option (NONE / REQUIRED_ONLY / ALL).
- Marks useBeanValidation as deprecated in its description.
- Resolves precedence in processOpts(): explicit beanValidationMode wins
  over useBeanValidation; warning logged when both are set or when only
  useBeanValidation is set.
- Spring HTTP Interface library forces beanValidationMode=NONE.
- Pageable/Sort @Min/@Max constraints now gated on mode == ALL (format
  constraints follow the ALL-only rule)."
```

---

## Task 3: Mechanical rename of `useBeanValidation` → `beanValidationModeNone` in templates (no semantic changes)

**Files:** all 21 template files listed in the File Structure section. This task is *purely a rename* — no new behavior. Format-constraint gating happens in Task 4.

- [ ] **Step 1: Verify the current set of files referencing `useBeanValidation`**

Run: `grep -rln "useBeanValidation" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/ | sort`

Expected output: exactly 21 files (the list in File Structure above). If the count differs, **stop and update the plan** — a template was added or removed since plan-writing.

- [ ] **Step 2: Apply the rename to each template**

For each of the 21 files, perform these two edits (use `Edit` with `replace_all=true`):

  - Replace `{{#useBeanValidation}}` with `{{^beanValidationModeNone}}`.
  - Replace `{{^useBeanValidation}}` with `{{#beanValidationModeNone}}`.
  - Replace `{{/useBeanValidation}}` with `{{/beanValidationModeNone}}`.

The third edit is the close-tag rewrite. It's safe to do in any order because the close tag's name is now uniform (`beanValidationModeNone`) regardless of whether it pairs with `#` or `^`.

Concrete example for `bodyParams.mustache` (line 1):

Before:
```mustache
{{#isBodyParam}}{{>paramDoc}}{{#useBeanValidation}} {{>beanValidationBodyParams}}@Valid{{/useBeanValidation}} @RequestBody{{^required}}(required = false){{/required}} {{^reactive}}{{>nullableAnnotation}}{{>optionalDataType}}{{/reactive}}{{#reactive}}{{^isArray}}Mono<{{{dataType}}}>{{/isArray}}{{#isArray}}Flux<{{{baseType}}}>{{/isArray}}{{/reactive}} {{paramName}}{{/isBodyParam}}
```

After:
```mustache
{{#isBodyParam}}{{>paramDoc}}{{^beanValidationModeNone}} {{>beanValidationBodyParams}}@Valid{{/beanValidationModeNone}} @RequestBody{{^required}}(required = false){{/required}} {{^reactive}}{{>nullableAnnotation}}{{>optionalDataType}}{{/reactive}}{{#reactive}}{{^isArray}}Mono<{{{dataType}}}>{{/isArray}}{{#isArray}}Flux<{{{baseType}}}>{{/isArray}}{{/reactive}} {{paramName}}{{/isBodyParam}}
```

For `pojo.mustache` (lines 217-222), the existing block:
```mustache
  {{#useBeanValidation}}
  {{>beanValidation}}{{! prevent indent}}
  {{/useBeanValidation}}
  {{^useBeanValidation}}
  {{#required}}@NotNull{{/required}}
  {{/useBeanValidation}}
```

becomes:
```mustache
  {{^beanValidationModeNone}}
  {{>beanValidation}}{{! prevent indent}}
  {{/beanValidationModeNone}}
  {{#beanValidationModeNone}}
  {{#required}}@NotNull{{/required}}
  {{/beanValidationModeNone}}
```

**Wait** — the `{{^useBeanValidation}}…{{#required}}@NotNull{{/required}}…` block at line 220-222 is the **buggy code from issue #23751**: it emits `@NotNull` when bean validation is supposedly disabled, depending on a `jakarta.validation.constraints.NotNull` import that may be absent. The original `fix-16441` two commits replaced it. We must **also remove that `@NotNull` line** in this rename pass (the `Objects.requireNonNull` runtime safety substitute is added in Task 5).

So the **actual** replacement for `pojo.mustache` lines 217-222 is:

```mustache
  {{^beanValidationModeNone}}
  {{>beanValidation}}{{! prevent indent}}
  {{/beanValidationModeNone}}
```

(The `{{#beanValidationModeNone}}…@NotNull…{{/beanValidationModeNone}}` block is deleted entirely — Task 5 reintroduces the *correct* runtime null-check.)

For `model.mustache` (lines 14-20), the existing block:
```mustache
{{#useBeanValidation}}
import {{javaxPackage}}.validation.Valid;
import {{javaxPackage}}.validation.constraints.*;
{{/useBeanValidation}}
{{^useBeanValidation}}
import {{javaxPackage}}.validation.constraints.NotNull;
{{/useBeanValidation}}
```

becomes:
```mustache
{{^beanValidationModeNone}}
import {{javaxPackage}}.validation.Valid;
import {{javaxPackage}}.validation.constraints.*;
{{/beanValidationModeNone}}
```

(The `{{^useBeanValidation}}…NotNull import…{{/useBeanValidation}}` block is removed for the same reason as in `pojo.mustache` — emitting an import for an annotation that is no longer used in `NONE` mode.)

For all other files, the rename is purely mechanical (no deletions). The two files above (`pojo.mustache`, `model.mustache`) are the only special cases.

- [ ] **Step 3: Verify no `useBeanValidation` references remain**

Run: `grep -rn "useBeanValidation" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/`
Expected: no output (zero matches).

If matches remain, edit the offending file(s) and re-run.

- [ ] **Step 4: Verify the new flag is referenced in the expected number of places**

Run: `grep -rn "beanValidationModeNone\|beanValidationModeAll\|beanValidationModeRequiredOnly" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/ | wc -l`
Expected: at least 30 lines (the original `useBeanValidation` references minus the two deleted blocks). The exact number depends on closing tags; verify it is **not zero** and is in the expected ballpark.

- [ ] **Step 5: Compile and run existing tests**

Run: `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest -q`
Expected: BUILD SUCCESS. Existing tests use `additionalProperties.put(USE_BEANVALIDATION, true|false)` which now flows through `setBeanValidationMode` → templates see `beanValidationModeNone` flag correctly. Output should be byte-identical to before for `useBeanValidation=true` (mode=ALL has the same behavior as the old `{{#useBeanValidation}}` branch) and for `useBeanValidation=false` (mode=NONE skips the validation block entirely).

If a test fails, the most likely cause is a test that asserts on the *now-deleted* `import jakarta.validation.constraints.NotNull;` line in `model.mustache` or the `@NotNull` line in `pojo.mustache` — those assertions are testing the bug, not the desired behavior. Update such tests to assert the new (correct) behavior: when validation is disabled, the import and the annotation should *both* be absent.

- [ ] **Step 6: Commit**

```bash
git add modules/openapi-generator/src/main/resources/JavaSpring/
git commit -m "refactor(spring): rename useBeanValidation template flag to beanValidationModeNone (#23751)

Mechanical rename of {{#useBeanValidation}}/{{^useBeanValidation}} blocks
across 21 JavaSpring templates to use the new {{^beanValidationModeNone}}/
{{#beanValidationModeNone}} flags. Behavior is unchanged for the two
existing modes (true/ALL and false/NONE).

Also removes the buggy 'import NotNull' / '@NotNull' lines that emitted
when validation was disabled (root cause of #23751). Runtime null-safety
substitute follows in a separate commit."
```

---

## Task 4: Gate format-constraint annotations on `beanValidationModeAll`

**Files:**
- Modify: `modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache`

This is the only template that needs the `REQUIRED_ONLY`-vs-`ALL` distinction. `beanValidationCore.mustache` contains *only* format constraints (`@Pattern`, `@Size`, `@Email`, `@Min`, `@Max`, `@DecimalMin`, `@DecimalMax`); none of them belong in `REQUIRED_ONLY`. We wrap the entire body in `{{#beanValidationModeAll}}…{{/beanValidationModeAll}}`.

- [ ] **Step 1: Read the current file**

Run: `Read modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache`
Note: the file is one long line of mustache pragmas (no real newlines in the meaningful content — line breaks are inside `{{!…}}` comments). Treat the entire content from the first non-whitespace character to the last as the body to wrap.

- [ ] **Step 2: Wrap the entire body in the new gate**

Use `Write` (since the file is small and a wholesale rewrite is cleaner than a fragile `Edit`). The new content is the existing content prefixed with `{{#beanValidationModeAll}}` and suffixed with `{{/beanValidationModeAll}}`. The trailing newline of the file is preserved.

Concretely, the file becomes:

```mustache
{{#beanValidationModeAll}}{{^isUuid}}{{#pattern}}{{^isByteArray}}@Pattern(regexp = "{{{pattern}}}"{{#vendorExtensions.x-pattern-message}}, message = "{{vendorExtensions.x-pattern-message}}"{{/vendorExtensions.x-pattern-message}}) {{/isByteArray}}{{/pattern}}{{!
minLength && maxLength set
}}{{#minLength}}{{#maxLength}}@Size(min = {{minLength}}, max = {{maxLength}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxLength}}{{/minLength}}{{!
minLength set, maxLength not
}}{{#minLength}}{{^maxLength}}@Size(min = {{minLength}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxLength}}{{/minLength}}{{!
minLength not set, maxLength set
}}{{^minLength}}{{#maxLength}}@Size(max = {{.}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxLength}}{{/minLength}}{{!
@Size: minItems && maxItems set
}}{{#minItems}}{{#maxItems}}@Size(min = {{minItems}}, max = {{maxItems}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxItems}}{{/minItems}}{{!
@Size: minItems set, maxItems not
}}{{#minItems}}{{^maxItems}}@Size(min = {{minItems}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxItems}}{{/minItems}}{{!
@Size: minItems not set && maxItems set
}}{{^minItems}}{{#maxItems}}@Size(max = {{.}}{{#vendorExtensions.x-size-message}}, message = "{{vendorExtensions.x-size-message}}"{{/vendorExtensions.x-size-message}}) {{/maxItems}}{{/minItems}}{{!
@Email: useBeanValidation
}}{{#isEmail}}{{#beanValidationModeAll}}@{{javaxPackage}}.validation.constraints.Email {{/beanValidationModeAll}}{{!
@Email: performBeanValidation exclusive
}}{{^beanValidationModeAll}}{{#performBeanValidation}}@org.hibernate.validator.constraints.Email {{/performBeanValidation}}{{/beanValidationModeAll}}{{/isEmail}}{{!
check for integer or long / all others=decimal type with @Decimal*
isInteger set
}}{{#isInteger}}{{#minimum}}@Min(value = {{.}}{{#vendorExtensions.x-minimum-message}}, message = "{{vendorExtensions.x-minimum-message}}"{{/vendorExtensions.x-minimum-message}}) {{/minimum}}{{#maximum}}@Max(value = {{.}}{{#vendorExtensions.x-maximum-message}}, message = "{{vendorExtensions.x-maximum-message}}"{{/vendorExtensions.x-maximum-message}}) {{/maximum}}{{/isInteger}}{{!
isLong set
}}{{#isLong}}{{#minimum}}@Min(value = {{.}}L{{#vendorExtensions.x-minimum-message}}, message = "{{vendorExtensions.x-minimum-message}}"{{/vendorExtensions.x-minimum-message}}) {{/minimum}}{{#maximum}}@Max(value = {{.}}L{{#vendorExtensions.x-maximum-message}}, message = "{{vendorExtensions.x-maximum-message}}"{{/vendorExtensions.x-maximum-message}}) {{/maximum}}{{/isLong}}{{!
Not Integer, not Long => we have a decimal value!
}}{{^isInteger}}{{^isLong}}{{#minimum}}@DecimalMin(value = "{{minimum}}"{{#exclusiveMinimum}}, inclusive = false{{/exclusiveMinimum}}{{#vendorExtensions.x-minimum-message}}, message = "{{vendorExtensions.x-minimum-message}}"{{/vendorExtensions.x-minimum-message}}) {{/minimum}}{{#maximum}}@DecimalMax(value = "{{maximum}}"{{#exclusiveMaximum}}, inclusive = false{{/exclusiveMaximum}}{{#vendorExtensions.x-maximum-message}}, message = "{{vendorExtensions.x-maximum-message}}"{{/vendorExtensions.x-maximum-message}}) {{/maximum}}{{/isLong}}{{/isInteger}}{{/isUuid}}{{/beanValidationModeAll}}
```

**Note:** Task 3 already converted the `{{#useBeanValidation}}…@Email…{{/useBeanValidation}}` and `{{^useBeanValidation}}…hibernate Email…{{/useBeanValidation}}` blocks (lines 14-17 of the old file) to use `beanValidationModeNone` flags. In the rewrite above, those become `beanValidationModeAll` instead — because `@Email` is a format constraint, not a required-ness check, and should therefore *not* emit in `REQUIRED_ONLY` mode. Adjust the inner gates accordingly: the file content shown above is the **final** state that overrides whatever Task 3 produced inside this file.

- [ ] **Step 3: Verify the change**

Run: `grep -c "beanValidationModeAll" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache`
Expected: at least 4 (outer wrap open + close, plus inner Email gates).

Run: `grep -c "beanValidationModeNone" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache`
Expected: 0 (the `beanValidationModeAll` rewrite supersedes Task 3's renames inside this file).

- [ ] **Step 4: Run existing tests**

Run: `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest -q`
Expected: BUILD SUCCESS. Existing tests use `useBeanValidation=true` (→ `ALL`) which sets `beanValidationModeAll=true`, so the wrapped body emits exactly as before.

- [ ] **Step 5: Commit**

```bash
git add modules/openapi-generator/src/main/resources/JavaSpring/beanValidationCore.mustache
git commit -m "feat(spring): gate format-constraint annotations on beanValidationModeAll (#23751)

beanValidationCore emits @Pattern, @Size, @Email, @Min, @Max, @DecimalMin,
@DecimalMax — all format/value constraints that don't belong in
REQUIRED_ONLY mode. Wrap the entire partial body in
{{#beanValidationModeAll}} so REQUIRED_ONLY emits @NotNull/@Valid only."
```

---

## Task 5: Add `Objects.requireNonNull` runtime null-safety in `pojo.mustache` for NONE mode

**Files:**
- Modify: `modules/openapi-generator/src/main/resources/JavaSpring/pojo.mustache`

This restores the runtime safety the original Spring fix-16441 commit (`6a216ff967e`) introduced, but now properly scoped to `beanValidationModeNone` and applied to all four assignment sites (constructor with required args, all-args constructor, fluent setter, regular setter) for required fields. Nested behavior must match the design: in `NONE` mode, required-field assignments are wrapped in `Objects.requireNonNull(...)` to fail fast at construction time.

- [ ] **Step 1: Verify `Objects` is already imported in `pojo.mustache`**

Run: `grep -n "^import java.util.Objects" /Users/ppribula/Work/GitHub/openapi-generator/modules/openapi-generator/src/main/resources/JavaSpring/model.mustache`
Expected: line 4: `import java.util.Objects;`

`pojo.mustache` is included from `model.mustache`, which already has `import java.util.Objects;` at line 4 (see line range from File Structure exploration). No new import needed.

- [ ] **Step 2: Wrap the constructor-with-required-args assignment (around old line 115)**

In Task 3's output, the constructor assignment at the old line 115 reads:
```mustache
    this.{{name}} = {{name}};
```

(inside `{{^openApiNullable}}…{{/openApiNullable}}` and within the `{{#required}}…{{/required}}` block of `vars`).

Replace it with:
```mustache
    this.{{name}} = {{#beanValidationModeNone}}Objects.requireNonNull({{name}}, "{{name}} cannot be null"){{/beanValidationModeNone}}{{^beanValidationModeNone}}{{name}}{{/beanValidationModeNone}};
```

Use `Edit` with a unique surrounding context to disambiguate from the other identical `this.{{name}} = {{name}};` lines:

`old_string`:
```
    {{^openApiNullable}}
    this.{{name}} = {{name}};
    {{/openApiNullable}}
    {{/required}}
    {{/vars}}
  }
  {{/hasRequired}}
  {{/generatedConstructorWithRequiredArgs}}
```

`new_string`:
```
    {{^openApiNullable}}
    this.{{name}} = {{#beanValidationModeNone}}Objects.requireNonNull({{name}}, "{{name}} cannot be null"){{/beanValidationModeNone}}{{^beanValidationModeNone}}{{name}}{{/beanValidationModeNone}};
    {{/openApiNullable}}
    {{/required}}
    {{/vars}}
  }
  {{/hasRequired}}
  {{/generatedConstructorWithRequiredArgs}}
```

- [ ] **Step 3: Wrap the all-args-constructor assignment (around old line 137)**

Locate the all-args-constructor block (`{{#vendorExtensions.x-java-all-args-constructor}}…{{/vendorExtensions.x-java-all-args-constructor}}`). It contains:

```mustache
  {{^openApiNullable}}
      this.{{name}} = {{name}};
  {{/openApiNullable}}
```

Note the all-args constructor iterates `{{#vars}}` (not `{{#requiredVars}}`), so it assigns *every* var, not just required ones. We only want `requireNonNull` on required vars. Replace the `this.{{name}} = {{name}};` line with the conditional, but only inside `{{#required}}` — wait, the existing block doesn't currently nest `{{#required}}` here. We need to add it.

Refactor the inner block from:
```mustache
  {{^openApiNullable}}
      this.{{name}} = {{name}};
  {{/openApiNullable}}
```

to:
```mustache
  {{^openApiNullable}}
      this.{{name}} = {{#required}}{{#beanValidationModeNone}}Objects.requireNonNull({{name}}, "{{name}} cannot be null"){{/beanValidationModeNone}}{{^beanValidationModeNone}}{{name}}{{/beanValidationModeNone}}{{/required}}{{^required}}{{name}}{{/required}};
  {{/openApiNullable}}
```

Use `Edit` with the surrounding `{{#vendorExtensions.x-java-all-args-constructor}}` context to disambiguate. The full `old_string` to use is the seven lines from `{{#vars}}` to `{{/vars}}` *inside* the all-args-constructor block — see the file at lines 132-139 of the current state.

- [ ] **Step 4: Wrap the fluent setter assignment (around old line 152)**

The fluent setter block contains:
```mustache
    {{^openApiNullable}}
    this.{{name}} = {{name}};
    {{/openApiNullable}}
    return this;
  }
```

The fluent setter is per-`vars` (any field), so we again gate on `{{#required}}`. Replace the inner assignment with:

```mustache
    {{^openApiNullable}}
    this.{{name}} = {{#required}}{{#beanValidationModeNone}}Objects.requireNonNull({{name}}, "{{name}} cannot be null"){{/beanValidationModeNone}}{{^beanValidationModeNone}}{{name}}{{/beanValidationModeNone}}{{/required}}{{^required}}{{name}}{{/required}};
    {{/openApiNullable}}
    return this;
  }
```

Use the surrounding `return this;` line plus the closing brace as disambiguating context for `Edit`.

- [ ] **Step 5: Wrap the standard setter assignment (around old line 250)**

The standard setter (`public void {{setter}}(…)`) currently reads:
```mustache
  public void {{setter}}({{>nullableAnnotation}}{{>nullableDataType}} {{name}}) {
    this.{{name}} = {{name}};
  }
```

Replace with:
```mustache
  public void {{setter}}({{>nullableAnnotation}}{{>nullableDataType}} {{name}}) {
    this.{{name}} = {{#required}}{{#beanValidationModeNone}}Objects.requireNonNull({{name}}, "{{name}} cannot be null"){{/beanValidationModeNone}}{{^beanValidationModeNone}}{{name}}{{/beanValidationModeNone}}{{/required}}{{^required}}{{name}}{{/required}};
  }
```

- [ ] **Step 6: Compile and run existing tests**

Run: `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest -q`
Expected: BUILD SUCCESS. For all `useBeanValidation=true` tests (→ ALL → `beanValidationModeNone=false`), the conditional collapses to `this.{{name}} = {{name}};` — byte-identical to before. For `useBeanValidation=false` tests (→ NONE), the assignments are now wrapped in `Objects.requireNonNull(...)`. Some existing tests may assert on the raw assignment form; if they fail, inspect the generated output by running the generator manually and update assertions to accept the wrapped form (or note these as test-update follow-ups in the PR — but per the test scope statement at the top of this plan, we are not adding new tests; existing tests that break should still be triaged).

**Important triage rule:** If a test breaks due to this change, it is *expected* if the test was asserting on the buggy `useBeanValidation=false` path's output. The fix is to update the assertion (the contract of `useBeanValidation=false` is now "no jakarta + runtime null-checks", which is the design intent). Document any such assertion updates in the commit message.

- [ ] **Step 7: Commit**

```bash
git add modules/openapi-generator/src/main/resources/JavaSpring/pojo.mustache
git commit -m "fix(spring): wrap required-field assignments with Objects.requireNonNull in NONE mode (#23751)

In NONE mode, no jakarta.validation.NotNull annotation is emitted, so
nothing enforces required-ness at runtime. Wrap the four assignment
sites (constructor with required args, all-args constructor, fluent
setter, regular setter) with Objects.requireNonNull for required fields.

Other modes (ALL, REQUIRED_ONLY) emit @NotNull as before and the
conditional collapses to a plain assignment."
```

---

## Task 6: Regenerate samples and verify zero diff

**Files:**
- Modify: any `samples/` outputs that diff (expected: zero diff).

This task confirms the boolean→mode mapping is identity for every existing Spring sample config. Existing configs all set `useBeanValidation=true` or omit it (defaulting to true → `ALL`), so output should be byte-identical.

- [ ] **Step 1: Identify Spring sample configs**

Run: `ls bin/configs/ | grep -E "^(spring|kotlin-spring)" | head -30`
Expected: list of YAML config files.

Spring configs include (non-exhaustive): `spring-boot.yaml`, `spring-cloud-feign.yaml`, `spring-boot-virtualan.yaml`, `springboot-petstore-server.yaml`, `springboot-petstore-server-3-with-virtualan.yaml`, etc.

- [ ] **Step 2: Build the generator JAR**

Run: `./mvnw -pl modules/openapi-generator-cli -am package -q -DskipTests`
Expected: BUILD SUCCESS. Output JAR at `modules/openapi-generator-cli/target/openapi-generator-cli.jar`.

- [ ] **Step 3: Regenerate one Spring sample as smoke test**

Run: `./bin/generate-samples.sh bin/configs/spring-boot-petstore-server.yaml 2>&1 | tail -10`
(Replace `spring-boot-petstore-server.yaml` with whichever spring config exists — confirm the exact filename in Step 1 first.)
Expected: BUILD/generation succeeds. No errors.

- [ ] **Step 4: Diff the regenerated sample**

Run: `git diff --stat samples/`
Expected: zero changes (or, at most, whitespace-only changes if line endings drift).

If non-trivial changes appear, **stop and investigate**. Most likely cause: a template was edited beyond the rename (a typo or stray character introduced); inspect the diff for the affected file and reconcile.

- [ ] **Step 5: Regenerate all Spring sample configs**

Run: `for cfg in bin/configs/*spring*.yaml bin/configs/kotlin-spring*.yaml; do echo "==> $cfg"; ./bin/generate-samples.sh "$cfg" 2>&1 | tail -3; done`
Expected: all complete without error.

(The `kotlin-spring*` glob is included only if any kotlin-spring config exists; that generator does not use `useBeanValidation` from JavaSpring's templates, so it should be untouched, but regenerating confirms no accidental cross-impact.)

- [ ] **Step 6: Final diff check**

Run: `git status samples/ && git diff --stat samples/`
Expected: zero changes (modulo whitespace).

If only whitespace changes appear, accept them (they're not behavioral). If real changes appear, treat as a regression: roll back, identify the offending template change, fix, and re-run from Step 3.

- [ ] **Step 7: Commit (only if there are sample changes)**

```bash
# Only if `git status samples/` shows changes
git add samples/
git commit -m "samples(spring): regenerate after beanValidationMode introduction (#23751)

No behavioral change for existing configs; all Spring samples use
useBeanValidation=true (mapped to beanValidationMode=ALL) and produce
identical output."
```

If there are zero changes, skip this commit (an empty commit is undesirable).

---

## Task 7: Regenerate `docs/generators/spring.md` and final smoke check

**Files:**
- Modify: `docs/generators/spring.md` (auto-generated; regenerated by build).

- [ ] **Step 1: Regenerate generator docs**

Run: `./bin/meta-codegen.sh 2>&1 | tail -5`
Expected: BUILD SUCCESS.

This script regenerates `docs/generators/*.md` from CLI option metadata. The change here is the new `beanValidationMode` row in `docs/generators/spring.md` and the updated description for `useBeanValidation`.

- [ ] **Step 2: Verify the doc diff**

Run: `git diff docs/generators/spring.md`
Expected: a new `beanValidationMode` row added, and the `useBeanValidation` row's description updated. **No other rows** should change. If other rows changed, the doc generator picked up unrelated drift; inspect and reconcile.

- [ ] **Step 3: Verify spec.md and other generator docs are unchanged**

Run: `git diff docs/generators/ | grep -E "^(\+\+\+|---)" | sort -u`
Expected: only `docs/generators/spring.md` listed. If other files appear, the doc regen has cross-contaminated; inspect.

- [ ] **Step 4: Run the full SpringCodegenTest one more time as final regression net**

Run: `./mvnw -pl modules/openapi-generator -am test -Dtest=SpringCodegenTest -q`
Expected: BUILD SUCCESS.

- [ ] **Step 5: Manual end-to-end compile gate**

This is the verification that issue #23751 is actually fixed. Generate a tiny Spring project with `useBeanValidation=false` (== `beanValidationMode=NONE`) without the Jakarta Validation dependency and confirm it compiles.

Run:
```bash
mkdir -p /tmp/openapi-23751-smoke && cd /tmp/openapi-23751-smoke
cat > openapi.yaml <<'EOF'
openapi: 3.0.0
info: { title: smoke, version: 1.0.0 }
paths:
  /things/{id}:
    get:
      operationId: getThing
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          description: ok
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Thing' }
components:
  schemas:
    Thing:
      type: object
      required: [name]
      properties:
        name: { type: string, minLength: 1, maxLength: 64 }
        nickname: { type: string }
EOF
java -jar "$OLDPWD/modules/openapi-generator-cli/target/openapi-generator-cli.jar" generate \
  -i openapi.yaml -g spring -o out \
  --additional-properties=beanValidationMode=NONE,documentationProvider=none,annotationLibrary=none,interfaceOnly=true
grep -rn "jakarta.validation" out/src/ || echo "OK: no jakarta.validation references"
grep -rn "Objects.requireNonNull" out/src/ | head -3
```

Expected:
- No occurrences of `jakarta.validation` in `out/src/`.
- At least one `Objects.requireNonNull` in `out/src/main/java/.../Thing.java`.

If `jakarta.validation` references *do* appear in `NONE` mode, **stop** — issue #23751 is not fully fixed and a template was missed. Re-run the `grep` from Task 3 Step 3 and audit.

- [ ] **Step 6: Commit doc regeneration**

```bash
git add docs/generators/spring.md
git commit -m "docs(spring): regenerate spring.md with beanValidationMode option (#23751)"
```

---

## Self-Review (post-write)

This section is the author's own gut-check — not a sub-agent dispatch.

**Spec coverage:**
- Architecture (two coexisting options, precedence table) → Tasks 1, 2.
- Mustache flag exposure (3 boolean flags) → Task 1 Step 5 (in `setBeanValidationMode`).
- Spring HTTP Interface forcing → Task 2 Step 4.
- Pageable/Sort gating change → Task 2 Step 5.
- Template flag migration (rename + format-constraint gating + bug-fix deletions) → Tasks 3, 4.
- `Objects.requireNonNull` for NONE mode → Task 5.
- Sample regeneration → Task 6.
- Auto-generated docs → Task 7.
- New tests → **deliberately omitted per scope statement at top.**

**Placeholder scan:** No "TBD"/"TODO"/"add appropriate X". Specific line numbers reference the file's current state on `origin/master` (HEAD `c22c0f5d842`).

**Type consistency:**
- `BEAN_VALIDATION_MODE` constant — used identically in Tasks 1, 2.
- `BeanValidationMode` enum — defined in Task 1, referenced in Task 2.
- `setBeanValidationMode(BeanValidationMode)` — defined in Task 1, called in Task 2.
- Mustache flag names `beanValidationModeNone` / `beanValidationModeRequiredOnly` / `beanValidationModeAll` — used identically in Tasks 1, 3, 4, 5.

**Risk areas to watch during execution:**
1. Task 3 deletes the buggy `import NotNull` and `@NotNull` lines. Existing tests asserting on those lines (testing-the-bug) will fail and need updating — that's not adding new tests, it's correcting wrong assertions; the test-scope statement permits this.
2. Task 5 wraps assignments in `Objects.requireNonNull` for required fields in NONE mode. Existing `useBeanValidation=false` tests may assert on the raw `this.x = x;` form; same triage as above.
3. Task 6 regenerates samples. Zero diff is the success criterion; any non-zero diff means a template change had unintended scope.
