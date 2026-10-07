# DevOps Group 22 | Team & Requirement Allocation

## Functional Requirements

The **SET09803 DevOps coursework specification** lists **32 requirements**. Group 22 numbers them **R01–R32 in the order the specification lists them**. The same IDs are used in GitHub issue titles, branch names, use cases and the README evidence table.

Requirements are grouped into **six use cases**. Each person owns **their own Java classes**, so nobody edits anyone else's files and nobody waits on anyone else's code.

---

# Team Allocation

| Team Member    | Matriculation Number | Functional Area                         | Requirements      | Count |
| -------------- | -------------------- | --------------------------------------- | ----------------- | ----: |
| MoeSwamPyae    | `40858561`           | Country Reports                         | R01–R06           | 6 |
| Yashiro        | `TBC`                | City Reports – All cities               | R07–R11           | 5 |
| Raysharris     | `TBC`                | City Reports – Top N cities             | R12–R16           | 5 |
| Ye Yint Aung   | `40840498`           | Capital City Reports                    | R17–R22           | 6 |
| Mohammad Hasan | `40805651`           | World Population, Breakdowns & Language | R23–R25, R26, R32 | 5 |
| Sandiisme      | `40841071`           | Population of a Named Place             | R27–R31           | 5 |
| **Total**      |                      |                                         |                   | **32** |

---

# Functional Areas and Use Cases

| Use Case | Functional Area        | Requirements | Owner(s)                                  | File                                       |
| -------- | ---------------------- | ------------ | ----------------------------------------- | ------------------------------------------ |
| **UC01** | Country Reports        | R01–R06      | MoeSwamPyae                               | `use-cases/UC01-country-reports.md`        |
| **UC02** | City Reports           | R07–R16      | Yashiro, Raysharris                       | `use-cases/UC02-city-reports.md`           |
| **UC03** | Capital City Reports   | R17–R22      | Ye Yint Aung                              | `use-cases/UC03-capital-city-reports.md`   |
| **UC04** | Population Breakdowns  | R23–R25      | Mohammad Hasan                            | `use-cases/UC04-population-breakdowns.md`  |
| **UC05** | Population Information | R26–R31      | Sandiisme (R27–R31), Mohammad Hasan (R26) | `use-cases/UC05-population-information.md` |
| **UC06** | Language Report        | R32          | Mohammad Hasan                            | `use-cases/UC06-language-report.md`        |

All six appear as ellipses on one diagram:

`use-cases/use-case-diagram.svg`

---

# Requirement Allocation

## UC01 – Country Reports · MoeSwamPyae

**Columns:** Code, Name, Continent, Region, Population, Capital.

| ID | Functional Requirement |
| -- | ---------------------- |
| **R01** | All the countries in the world organised by largest population to smallest. |
| **R02** | All the countries in a continent organised by largest population to smallest. |
| **R03** | All the countries in a region organised by largest population to smallest. |
| **R04** | The top N populated countries in the world where N is provided by the user. |
| **R05** | The top N populated countries in a continent where N is provided by the user. |
| **R06** | The top N populated countries in a region where N is provided by the user. |

---

## UC02 – City Reports

**Columns:** Name, Country, District, Population.

**Shared code:** whoever merges first creates `City` and `CityReports`. The other person adds methods.

### Yashiro – All Cities

| ID | Functional Requirement |
| -- | ---------------------- |
| **R07** | All the cities in the world organised by largest population to smallest. |
| **R08** | All the cities in a continent organised by largest population to smallest. |
| **R09** | All the cities in a region organised by largest population to smallest. |
| **R10** | All the cities in a country organised by largest population to smallest. |
| **R11** | All the cities in a district organised by largest population to smallest. |

### Raysharris – Top N Cities

| ID | Functional Requirement |
| -- | ---------------------- |
| **R12** | The top N populated cities in the world where N is provided by the user. |
| **R13** | The top N populated cities in a continent where N is provided by the user. |
| **R14** | The top N populated cities in a region where N is provided by the user. |
| **R15** | The top N populated cities in a country where N is provided by the user. |
| **R16** | The top N populated cities in a district where N is provided by the user. |

---

## UC03 – Capital City Reports · Ye Yint Aung

**Columns:** Name, Country, Population.

| ID | Functional Requirement |
| -- | ---------------------- |
| **R17** | All the capital cities in the world organised by largest population to smallest. |
| **R18** | All the capital cities in a continent organised by largest population to smallest. |
| **R19** | All the capital cities in a region organised by largest to smallest. |
| **R20** | The top N populated capital cities in the world where N is provided by the user. |
| **R21** | The top N populated capital cities in a continent where N is provided by the user. |
| **R22** | The top N populated capital cities in a region where N is provided by the user. |

---

## UC04 – Population Breakdowns · Mohammad Hasan

**Columns:** Name, Population, Population in cities (%), Population not in cities (%).

| ID | Functional Requirement |
| -- | ---------------------- |
| **R23** | The population of people, people living in cities, and people not living in cities in each continent. |
| **R24** | The population of people, people living in cities, and people not living in cities in each region. |
| **R25** | The population of people, people living in cities, and people not living in cities in each country. |

---

## UC05 – Population Information

**Output:** the name and the total population.

### Mohammad Hasan – World

| ID | Functional Requirement |
| -- | ---------------------- |
| **R26** | The population of the world. |

### Sandiisme – A Named Place

| ID | Functional Requirement |
| -- | ---------------------- |
| **R27** | The population of a continent. |
| **R28** | The population of a region. |
| **R29** | The population of a country. |
| **R30** | The population of a district. |
| **R31** | The population of a city. |

> Sandiisme writes the UC05 use case file. Mohammad Hasan adds the R26 line to it.

---

## UC06 – Language Report · Mohammad Hasan

| ID | Functional Requirement |
| -- | ---------------------- |
| **R32** | The number of people who speak Chinese, English, Hindi, Spanish and Arabic, from greatest number to smallest, including the percentage of the world population. |

---

# Avoiding Merge Conflicts

Each owner works in **their own files**:

| Owner | Model class | Report class |
| ----- | ----------- | ------------ |
| MoeSwamPyae | `Country` | `CountryReports` |
| Yashiro, Raysharris | `City` (created by whoever merges first) | `CityReports` (one adds methods after the other's PR is merged) |
| Ye Yint Aung | `CapitalCity` | `CapitalReports` |
| Mohammad Hasan | `PopulationReport` | `PopulationReports` (R23–R26), `LanguageReports` (R32) |
| Sandiisme | `PlacePopulation` | `PlacePopulationReports` |

## Shared Files

Only **two files are shared**. Keep your changes to them small:

- **`ReportPrinter.java`:** add **one** method for your report type, e.g. `printCountries`. Don't edit anyone else's method.
- **`App.java`:** add **only your own lines** to `main`, under a comment with your use case, e.g. `// UC01 – Country reports`.

**Before opening a PR:** run:

```bash
git pull origin develop