SET09803 DevOps · Group 22

# Code Review 2 Plan

Code Review 2 checks that our code is **tested** and **deployed**, and that all 32 requirements work. Each of us tests the code we wrote. Mohammad does the setup, the remaining requirements and all GitHub admin, so you only need to create your issues, do the work and open PRs.

Branch from and merge into: **develop** Tests go in: **src/test/java/com/napier/devops/**

## What the markers check

| Checked in Code Review 2 | Covered by |
| --- | --- |
| Unit tests (quality and coverage) | T01 T02 T04 T05 T07 T08 T10 T11 T13 T14 T21 |
| Integration tests | T03 T06 T09 T12 T15 T21 |
| CI running the tests on GitHub Actions | T16 |
| Deployment | T19 |
| Bug reporting system | T18 |
| Coverage badge (the other 4 badges already work) | T17 |
| All 32 requirements met (R26, R30, R31, R32 left) | T20 T22 |
| Kanban board and regular commits | Everyone |

## What you need to do

1. **Create your issues on GitHub.** For each of your tasks below, click **Copy title** and **Copy description**, then paste them into **Issues → New issue**. Mohammad sets the assignee, labels and board.
2. **Create a branch** from `develop` with the name given in the issue.
3. **Do the tasks in the issue, committing as you go.** Try to make at least **4–5 commits** per PR (see below).
4. **Run your tests**: right-click the test file in IntelliJ → **Run**.
5. **Open a pull request** into `develop` with `Closes #<issue number>` in the description. At least two teammates review it; Mohammad merges it.

Only change the files named in your issue.

## What a good commit looks like

GitHub counts your commits, and the markers read them. Several small, meaningful commits show steady work; one big commit at the end shows very little. Try to make at least 4–5 commits per PR.

### A good commit

- Does **one small thing**: adds one test, fixes one problem, or adds one comment block.
- Still builds, and the tests you've written so far pass.
- Has a message that says what changed, starting with a verb, under about 60 characters.
- Only contains files for this task. Never commit `target/`, `reports/` or `.idea/`.

### Messages

**Good:**

```
Add CountryTest class with Javadoc
Test Country constructor stores all fields
Test toString shows N/A for a missing capital
Rename test methods to describe the expected result
Address review: assert on country name, not index
```

**Avoid:** `update`, `fix`, `changes`, `wip`, `asdf`, or one commit with everything.

### Where your commits come from

1. Create the test file with its Javadoc comment.
2. Add each test method in its own commit.
3. Run the tests, then fix anything that fails in its own commit.
4. Tidy up: clearer test names, shared setup, comments.
5. Answer each review comment with its own commit, e.g. `Address review: …`.

## Two kinds of test

### Unit test · `XxxTest.java`

No database needed. Can start straight away.

```

```

### Integration test · `XxxIT.java`

Uses the real database through `DatabaseIT`, which gives you `con`. Start the database first with `docker compose up -d db`. Starts after T16.

```

```

Show tasks for

## Who does what

## Issue descriptions

Open a task to see exactly what to do. Use the buttons to copy it into a new GitHub issue.