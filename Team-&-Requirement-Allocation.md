# DevOps Group 22 | Team & Requirement Allocation

## Functional Requirements

The **SET09803 DevOps coursework specification** lists **32 requirements**. Group 22 numbers them **R01–R32 in the order the specification lists them**. The same IDs are used in GitHub issue titles, branch names, use cases and the README evidence table.

Requirements are grouped into **six functional areas**. Each area has **one use case** and **one owner** (two owners for city reports), so nobody waits on anyone else's code.

---

# Team Allocation

| Team Member    | GitHub Username        | Functional Area                  | Requirements | Count |
| -------------- | ---------------------- | -------------------------------- | ------------ | ----: |
| MoeSwamPyae    | `40858561-MoeSwamPyae` | Country Reports                  | R01–R06      |     6 |
| Yashiro        | `yashiroexe123456-cmd` | City Reports – All cities        | R07–R11      |     5 |
| Raysharris     | `raysharris822-sketch` | City Reports – Top N cities      | R12–R16      |     5 |
| Ye Yint Aung   | `YeYintAung`           | Capital City Reports             | R17–R22      |     6 |
| Mohammad Hasan | `mkhasan2605`          | Population Breakdowns & Language | R23–R25, R32 |     4 |
| Sandiisme      | `Sandiisme`            | Population Information           | R26–R31      |     6 |
| **Total**      |                        |                                  |              | **32** |

> Mohammad Hasan has fewer requirements because he set up the project infrastructure (Maven, Docker, CI, project board). See issues #8–#11.

---

# Functional Areas and Use Cases

| Use Case | Functional Area        | Requirements | Owner(s)            | File                                       |
| -------- | ---------------------- | ------------ | ------------------- | ------------------------------------------ |
| **UC01** | Country Reports        | R01–R06      | MoeSwamPyae         | `use-cases/UC01-country-reports.md`        |
| **UC02** | City Reports           | R07–R16      | Yashiro, Raysharris | `use-cases/UC02-city-reports.md`           |
| **UC03** | Capital City Reports   | R17–R22      | Ye Yint Aung        | `use-cases/UC03-capital-city-reports.md`   |
| **UC04** | Population Breakdowns  | R23–R25      | Mohammad Hasan      | `use-cases/UC04-population-breakdowns.md`  |
| **UC05** | Population Information | R26–R31      | Sandiisme           | `use-cases/UC05-population-information.md` |
| **UC06** | Language Report        | R32          | Mohammad Hasan      | `use-cases/UC06-language-report.md`        |

All six appear as ellipses on one diagram:

`use-cases/use-case-diagram.svg`

---

# Requirement Allocation

## UC01 – Country Reports · MoeSwamPyae

**Columns:** Code, Name, Continent, Region, Population, Capital.

| ID      | Functional Requirement                                                        |
| ------- | ----------------------------------------------------------------------------- |
| **R01** | All the countries in the world organised by largest population to smallest.   |
| **R02** | All the countries in a continent organised by largest population to smallest. |
| **R03** | All the countries in a region organised by largest population to smallest.    |
| **R04** | The top N populated countries in the world where N is provided by the user.   |
| **R05** | The top N populated countries in a continent where N is provided by the user. |
| **R06** | The top N populated countries in a region where N is provided by the user.    |

---

## UC02 – City Reports

**Columns:** Name, Country, District, Population.

**Shared code:** whoever merges first creates `City` and `CityReports`. The other person adds methods.

### Yashiro – All cities

| ID      | Functional Requirement                                                     |
| ------- | -------------------------------------------------------------------------- |
| **R07** | All the cities in the world organised by largest population to smallest.   |
| **R08** | All the cities in a continent organised by largest population to smallest. |
| **R09** | All the cities in a region organised by largest population to smallest.    |
| **R10** | All the cities in a country organised by largest population to smallest.   |
| **R11** | All the cities in a district organised by largest population to smallest.  |

### Raysharris – Top N cities

| ID      | Functional Requirement                                                     |
| ------- | -------------------------------------------------------------------------- |
| **R12** | The top N populated cities in the world where N is provided by the user.   |
| **R13** | The top N populated cities in a continent where N is provided by the user. |
| **R14** | The top N populated cities in a region where N is provided by the user.    |
| **R15** | The top N populated cities in a country where N is provided by the user.   |
| **R16** | The top N populated cities in a district where N is provided by the user.  |

---

## UC03 – Capital City Reports · Ye Yint Aung

**Columns:** Name, Country, Population.

| ID      | Functional Requirement                                                             |
| ------- | ---------------------------------------------------------------------------------- |
| **R17** | All the capital cities in the world organised by largest population to smallest.   |
| **R18** | All the capital cities in a continent organised by largest population to smallest. |
| **R19** | All the capital cities in a region organised by largest to smallest.               |
| **R20** | The top N populated capital cities in the world where N is provided by the user.   |
| **R21** | The top N populated capital cities in a continent where N is provided by the user. |
| **R22** | The top N populated capital cities in a region where N is provided by the user.    |

---

## UC04 – Population Breakdowns · Mohammad Hasan

**Columns:** Name, Population, Population in cities (%), Population not in cities (%).

| ID      | Functional Requirement                                                                                |
| ------- | ----------------------------------------------------------------------------------------------------- |
| **R23** | The population of people, people living in cities, and people not living in cities in each continent. |
| **R24** | The population of people, people living in cities, and people not living in cities in each region.    |
| **R25** | The population of people, people living in cities, and people not living in cities in each country.   |

---

## UC05 – Population Information · Sandiisme

**Output:** the name and the total population.

| ID      | Functional Requirement         |
| ------- | ------------------------------ |
| **R26** | The population of the world.   |
| **R27** | The population of a continent. |
| **R28** | The population of a region.    |
| **R29** | The population of a country.   |
| **R30** | The population of a district.  |
| **R31** | The population of a city.      |

---

## UC06 – Language Report · Mohammad Hasan

| ID      | Functional Requirement                                                                                                                                          |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **R32** | The number of people who speak Chinese, English, Hindi, Spanish and Arabic, from greatest number to smallest, including the percentage of the world population. |

---

# Workflow for Each Requirement

1. **Create a GitHub issue** titled `R<ID> – <requirement>`. Write it as a **user story** with **acceptance criteria**. It appears on the project board automatically.
2. **Assign yourself**, add the area label, and set **Sprint** when the team agrees.
3. Move the card to **In Progress** and create a branch from `develop`: `feature/<issue-number>-<short-name>`.
4. Test the SQL first, then implement the requirement.
5. Open a **Pull Request into `develop`** with `Closes #<issue-number>`. Move the card to **In PR**.
6. A **teammate reviews** it. CI must be green.
7. Merge. The issue closes and the card moves to **Done** automatically.
8. Add the screenshot to the README evidence table.

Worked example: `docs/WORKFLOW-EXAMPLE.md` (R23–R25).

---

# Project Board

```text
Todo  →  In Progress  →  In PR  →  Done