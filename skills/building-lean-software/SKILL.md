---
name: building-lean-software
description: Lean engineering for the simplest correct design with the fewest moving parts, dependencies, and abstractions. Use when you design, plan, implement, or review code, or when you add a dependency.
license: MIT
---

# Building Lean Software

Build **lean** software: the simplest design that correctly solves the problem, with the least code, dependencies, abstractions, and maintenance. Lean means the simplest correct solution that is easy to maintain. It does not mean the fewest lines of code.

## Which steps to run

- **Implement** a feature or a fix: do all steps.
- **Design** or **plan**: do steps 1 to 3. Give the acceptance criteria and the design as the result.
- **Review** code: use the rules in [Reference](#reference) and the [Definition of Done](#definition-of-done) as review criteria. Report each violation with its file and line.
- **Add a dependency**: use the order in [Reuse and dependencies](#reuse-and-dependencies-standard-library-first).

## Steps

### 1. Define the behavior (BDD)

1. Find the actual requirements.
2. Ask the user about each ambiguous business rule before you continue.
3. Write the acceptance criteria as observable outcomes. Use Given-When-Then scenarios where they make a criterion clearer.

Done when: each requirement has at least one acceptance criterion, and no business rule is ambiguous.

### 2. Find what exists

1. Read the related code, its conventions, and its dependencies.
2. For each capability that the change needs, find what the standard library, the framework, or the project already gives.

Done when: each needed capability has an existing source, or you have confirmed that no source exists.

### 3. Select the simplest design

1. Make the simplest design that satisfies all acceptance criteria.
2. If more than one design works, select the design with:
   - the least conceptual complexity,
   - the fewest moving parts,
   - the smallest reasonable code footprint,
   - the lowest maintenance cost,
   - the clearest behavior,
   - the easiest verification.
3. If the design is difficult to explain, look for a simpler one.

Done when: each component of the design traces to an acceptance criterion or to a correctness, security, or reliability need.

### 4. Red-green-refactor (TDD)

For each behavior that needs a test (see [Tests](#tests-tdd-and-bdd)), write the test first when that is practical:

1. **Red**: write a test for the behavior. Run it and make sure that it fails because the behavior is missing.
2. **Green**: write the minimum code that makes the test pass.
3. **Refactor**: make the code simpler while the tests stay green.

When a test-first loop is not practical, write the test directly after the code. When the change is documentation only, or the project has no test infrastructure, verify the result with another check, for example a build, a lint, or a manual run.

Done when: each acceptance criterion has a check that observes its outcome, and the tests that cover the changed code pass.

### 5. Review

1. Read the diff of your changes.
2. Remove each line, abstraction, and dependency in your changes that no acceptance criterion needs. Keep the code that correctness, security, or reliability needs.

Done when: each item in the [Definition of Done](#definition-of-done) is true.

## Definition of Done

- Each acceptance criterion has a test or another check that observes its outcome.
- The tests that cover the changed code pass.
- Your result names each check that you ran and each check that you could not run.
- Each rule in [Reference](#reference) is true for the change.

## Reference

### Simplicity (KISS)

- Write straightforward, explicit code that a new developer can read and change without help.
- Select **boring technology**: proven tools with well-known behavior.
- Keep the architecture in proportion to the actual requirements. Add a service, layer, interface, factory, wrapper, or dependency injection only when a concrete requirement justifies it.
- Optimize performance only where a measurement shows a need.

### Scope (YAGNI)

- Build only what the current requirements need. Each feature, configuration option, and extension point must trace to a current requirement.
- Keep rewrites inside the scope of the change. Refactor when the refactor makes the code meaningfully simpler or easier to maintain.

### Duplication (DRY)

- Keep each business rule and each piece of domain knowledge in a single source of truth.
- Extract an abstraction only when the repeated code expresses the same concept and the abstraction makes the design simpler. Duplication costs less than the **wrong abstraction**.

### Reuse and dependencies (standard library first)

Use the first source that covers the need:

1. The language standard library.
2. The framework.
3. Existing project code and dependencies.
4. For a complex, well-understood problem (parsing, serialization, validation, authentication, date arithmetic): a new, well-maintained library. For a trivial operation (strings, collections, null checks, simple transformations): a few lines of custom code.

Add a new dependency only when its value is larger than its maintenance, security, and complexity cost. General-purpose utility libraries (Lodash, Guava, Apache Commons) usually repeat what the standard library already gives.

### Tests (TDD and BDD)

- Test through public interfaces and observable outcomes, so that the tests survive a refactor.
- Use real collaborators where they are fast and reliable. Keep mocks and test infrastructure to the minimum.
- Write a test only when it protects a behavior or a business rule. Coverage is not a target.
- Scale the tests to the risk, but always protect correctness, security, and essential reliability.
- Where a Given-When-Then scenario makes a rule clearer, write it in business language that a non-technical stakeholder can read:

```gherkin
Given a customer has a valid account
When they submit a valid order
Then the order is accepted
```
