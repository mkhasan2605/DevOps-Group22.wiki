# DevOps Group 22 | Team & Requirement Allocation

## Functional Requirements

The following functional requirements are derived from the
**SET09803 DevOps Coursework Specification**.

The coursework specification states that there are **32 requirements**
in total. These requirements define the functionality that the
population-reporting system is expected to provide.

The requirements have been organised into functional areas and
allocated between the six members of Group 22 for implementation.

> **Note:** The requirement IDs (R01–R32) are Group 22's internal
> identifiers used to organise and track the requirements.

---

# Team Allocation

| Team Member | Matriculation Number | GitHub Username | Functional Area | Requirements |
|---|---|---|---|---:|
| MoeSwamPyae | `40858561` | `40858561-MoeSwamPyae` | Country Reports | 6 |
| Yashiro | `TBC` | `yashiroexe123456-cmd` | City Reports – General | 5 |
| Raysharris | `TBC` | `raysharris822-sketch` | City Reports – Top N | 5 |
| Ye Yint Aung | `40840498` | `YeYintAung` | Capital City Reports | 6 |
| Mohammad Hasan | `40805651` | `mkhasan2605` | Population Reports – Geographic | 5 |
| Sandiisme | `40841071` | `Sandiisme` | Population Information & Language | 5 |
| **Total** | | | | **32** |

---

# Functional Areas and Use Cases

The requirements have been grouped into six high-level functional
areas/use cases.

These groupings are intended to provide a clear structure for the
project and do not replace the individual R01–R32 requirements.

| Use Case | Functional Area | Requirements | Responsible Team Member(s) |
|---|---|---|---|
| **UC01** | Country Reports | R01–R06 | MoeSwamPyae |
| **UC02** | City Reports | R07–R16 | Yashiro, Raysharris |
| **UC03** | Capital City Reports | R17–R22 | Ye Yint Aung |
| **UC04** | Population Reports | R23–R25, R27–R28 | Mohammad Hasan |
| **UC05** | View Population Information | R26, R29–R31 | Sandiisme |
| **UC06** | Language Population Report | R32 | Sandiisme |

> **Note:** The six use cases are Group 22's proposed functional
> grouping of the coursework requirements. The coursework specification
> requires full use cases and a use case diagram but does not prescribe
> an exact number of use cases.

---

# Requirement Allocation

## UC01 – Country Reports

### MoeSwamPyae

**Functional Area:** Country Reports

| ID | Functional Requirement |
|---|---|
| **R01** | All countries in the world organised by largest population to smallest |
| **R02** | All countries in a continent organised by largest population to smallest |
| **R03** | All countries in a region organised by largest population to smallest |
| **R04** | Top N populated countries in the world |
| **R05** | Top N populated countries in a continent |
| **R06** | Top N populated countries in a region |

**Use Case:** `UC01 - Country Reports`

---

## UC02 – City Reports

### Yashiro

**Functional Area:** City Reports – General

| ID | Functional Requirement |
|---|---|
| **R07** | All cities in the world organised by largest population to smallest |
| **R08** | All cities in a continent organised by largest population to smallest |
| **R09** | All cities in a region organised by largest population to smallest |
| **R10** | All cities in a country organised by largest population to smallest |
| **R11** | All cities in a district organised by largest population to smallest |

**Use Case:** `UC02 - City Reports`

---

### Raysharris

**Functional Area:** City Reports – Top N

| ID | Functional Requirement |
|---|---|
| **R12** | Top N populated cities in the world |
| **R13** | Top N populated cities in a continent |
| **R14** | Top N populated cities in a region |
| **R15** | Top N populated cities in a country |
| **R16** | Top N populated cities in a district |

**Use Case:** `UC02 - City Reports`

> Yashiro and Raysharris are both working within **UC02 - City
> Reports**, but have separate requirement responsibilities.

---

## UC03 – Capital City Reports

### Ye Yint Aung

**Functional Area:** Capital City Reports

| ID | Functional Requirement |
|---|---|
| **R17** | All capital cities in the world organised by largest population to smallest |
| **R18** | All capital cities in a continent organised by largest population to smallest |
| **R19** | All capital cities in a region organised by largest population to smallest |
| **R20** | Top N populated capital cities in the world |
| **R21** | Top N populated capital cities in a continent |
| **R22** | Top N populated capital cities in a region |

**Use Case:** `UC03 - Capital City Reports`

---

## UC04 – Population Reports

### Mohammad Hasan

**Functional Area:** Population Reports – Geographic

| ID | Functional Requirement |
|---|---|
| **R23** | Population of people, people living in cities, and people not living in cities in each continent |
| **R24** | Population of people, people living in cities, and people not living in cities in each region |
| **R25** | Population of people, people living in cities, and people not living in cities in each country |
| **R27** | Population of the world |
| **R28** | Population of a continent |

**Use Case:** `UC04 - Population Reports`

---

## UC05 – View Population Information

### Sandiisme

**Functional Area:** Population Information

| ID | Functional Requirement |
|---|---|
| **R26** | Population of a city |
| **R29** | Population of a region |
| **R30** | Population of a country |
| **R31** | Population of a district |

**Use Case:** `UC05 - View Population Information`

---

## UC06 – Language Population Report

### Sandiisme

**Functional Area:** Language Population

| ID | Functional Requirement |
|---|---|
| **R32** | Number of people who speak Chinese, English, Hindi, Spanish and Arabic, including percentage of world population |

**Use Case:** `UC06 - Language Population Report`

---

# Requirement Ownership

Each functional requirement has one primary owner responsible for
implementation and tracking.

| Requirement Range | Primary Owner | Area |
|---|---|---|
| R01–R06 | MoeSwamPyae | Country Reports |
| R07–R11 | Yashiro | City Reports – General |
| R12–R16 | Raysharris | City Reports – Top N |
| R17–R22 | Ye Yint Aung | Capital City Reports |
| R23–R25, R27–R28 | Mohammad Hasan | Population Reports – Geographic |
| R26, R29–R31 | Sandiisme | Population Information |
| R32 | Sandiisme | Language Population Report |

---

# GitHub Issue and Project Workflow

For each assigned functional requirement, the responsible team member
should:

1. Add the requirement to the **Group 22 Product Backlog**.
2. Create a **GitHub Issue** for the requirement.
3. Write the requirement as a **User Story**.
4. Define **Acceptance Criteria**.
5. Assign the Issue to the responsible team member.
6. Link the Issue to the appropriate **Use Case**.
7. Add the Issue to the appropriate **Sprint** when agreed by the team.
8. Move the Issue through the GitHub Project workflow as work progresses.
9. Implement the requirement using the team's Git workflow.
10. Create a Pull Request for peer review.
11. Address any review comments.
12. Merge the approved Pull Request into `develop`.

---

# Suggested GitHub Project Workflow

The team should use a shared GitHub Project to track the work.

Suggested workflow:

```text
Product Backlog
       ↓
Sprint Backlog
       ↓
Working
       ↓
In Review
       ↓
Complete