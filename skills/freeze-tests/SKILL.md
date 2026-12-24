---
name: freeze-tests
description: Build a money path or other critical behavior test-first with tests the implementer may not change — numbered spec, tests written by a separate agent that cannot see the code, freeze commit, implementation, mutation check. Use when the user asks to freeze tests or wants independent tests, or before implementing payments, signing, authorization, ledgers, order execution or a contract.
argument-hint: "<behavior or spec file> | check"
---

# Freeze tests

When the same agent writes the code and then the tests, both share the same misunderstanding and the tests pass anyway. When a test fails, the cheapest way to green is to change the test. This method closes both doors: the tests come from the spec, written by someone who has not seen the code, and they are locked before the code is written.

Arguments: $ARGUMENTS

`check` means: run only step 6 and 7 on work that already has frozen tests.

## 0. Is it worth it?

Use it where a wrong result costs money, leaks access or cannot be undone: moving funds, signing, ledgers, authorization, order execution, state machines, contracts, migrations of real data.

Don't use it for UI, glue code, a rename, an exploratory spike, or behavior you can't state yet. Say so and suggest `/pbt` or plain tests instead. For a bug fix, one failing test that shows the bug is enough.

## 1. Write the spec

One file, `docs/designs/YYYY-MM-DD-<slug>.md`, or the design from `/design` if there is one. It holds:

- **Interface**: names, parameters, return values and errors, exactly. The tests are written against this, so it must be complete.
- **Numbered rules**, each one testable: `R1 A sweep pays only the treasury.` `R2 The same webhook twice credits once.`
- **What must never happen**, also numbered. These catch more than the happy path does.
- **Limits**: at each bound, say which side is allowed (`amount = cap is signed, cap + 1 is refused`).
- **Failures**: a timeout after sending, a crash between two writes, two workers at once, a restart.

Show the rules to the user and wait for a yes. A mistake here gets frozen too.

## 2. Tests from the spec, by a separate agent

Start a fresh subagent. Give it the spec, the repo's test conventions and fixtures, and nothing about how you plan to build it. Tell it:

- Write tests for every rule, through the public interface only. Put the rule id in the test's name or docstring.
- Don't read the implementation, its branch or its diff. If the code already exists, name the paths it must not open.
- Test each limit at the bound and one step past it. Add a property test where a rule holds for every input (see `/pbt`).
- If the spec is unclear, list the question. Don't guess.
- Report a table: rule id → tests. A rule without a test is a finding.

Answer its questions by fixing the spec, not by telling it what the code will do.

## 3. See them fail

Run them. Each must fail because the behavior is missing, not because of an import error, a typo or a missing fixture. Add stubs that raise `NotImplementedError` if imports are in the way. A test that already passes proves nothing yet: find out why.

## 4. Freeze

Commit the spec and tests alone, before any implementation:

`test(<module>): freeze tests for <behavior>`

Note the commit. It is the reference for step 6.

## 5. Implement

Write code until the frozen tests pass. You may add tests of your own in other files. You may not edit, skip, loosen or delete a frozen one, nor change shared fixtures or test config to get past it.

When a frozen test fails, the code is wrong until shown otherwise. If you believe the test is wrong, stop and show the user the rule, the test and why they disagree:

- **The spec is right, the test misreads it**: correct the test to match the rule.
- **The spec is wrong or incomplete**: change the spec first, then have the tests updated from it.

Either way it needs the user's yes and its own commit, `test(<module>): unfreeze R3, <reason>`, never mixed with code.

## 6. Check the freeze held

```bash
git diff <freeze-commit> -- <frozen test files> <spec> <conftest and fixtures they use>
```

Every line shown must belong to an unfreeze commit the user approved.

## 7. Check the tests bite

For each rule, break the code on purpose (drop the check, move the bound by one, swap the destination) and confirm that a frozen test fails. Then restore the code. If the repo keeps a mutation list, add the entries there. A break nobody notices is a missing test: have it written from the rule, not from the code.

## 8. Report

- Table: rule → tests → the break that was caught.
- Unfreezes, with reasons. "None" if there were none.
- What the frozen tests can't show: real networks, load, other services, a rule nobody thought of.

## Limits of the method

Frozen tests prove the code matches the spec, not that the spec is right. That is why the user approves step 1, and why a review by a fresh subagent (`/deep-review audit`) still follows.
