# PROG101 Assignment 1: Community Waste Reporting and Collection Tracker (CWRCT)

| | |
|---|---|
| **Student** | Abu Bakarr Bah |
| **Student ID** | 905006953 |
| **Course** | PROG101 Principles of Programming Logic and Design |
| **University** | Limkokwing University of Creative Technology, Sierra Leone |
| **Assignment** | Designing Logical Solutions for Sierra Leone Community Challenges |
| **Semester** | 01, September 2026 to January 2027 |

> This is a **design-only** project. As the assignment requires, it contains **no source code**: the solution is described with computational thinking, algorithms, pseudocode and flowcharts.

## 1. The community problem
In many communities in Freetown and other urban areas of Sierra Leone, waste is not collected fast enough. Residents have no simple way to report it, and collection crews have no clear rule for what to collect first. A blocked drain or medical waste can wait as long as ordinary household rubbish. This affects residents of crowded and low-lying settlements, market traders, children and the collectors themselves.

## 2. The proposed solution
CWRCT is a logical design for a system that:

1. lets residents report waste by **SMS**, through a community agent, or a simple app (no smartphone needed);
2. **validates** each report and **merges duplicates**;
3. gives every report a fair **priority score** (URGENT / HIGH / NORMAL);
4. **schedules** the most important reports first, within the trucks' daily capacity;
5. sends the resident an **SMS** at each stage (received, scheduled, collected);
6. produces a **daily summary** for ward officers.

### How the priority score works
| Factor | Points |
|---|---|
| Waste type: household / market / drain blockage / hazardous | 1 / 2 / 3 / 5 |
| Size: small / medium / large | 0 / 1 / 2 |
| Waiting time | +1 for every 2 days, maximum +3 |
| Drain blockage during rainy season | +1 |

**Score 6 or more = URGENT, 4 or 5 = HIGH, 3 or less = NORMAL.**
Example: a large drain blockage in the rainy season scores 3 + 2 + 0 + 1 = 6, so it is URGENT.

## 3. Repository contents
| Folder / file | What it contains |
|---|---|
| `report/PROG101_Assignment1_Report.pdf` | Full report: cover page, table of contents, rationale, algorithm, pseudocode, flowcharts, modules, expected outputs, references, GitHub evidence |
| `flowcharts/` | Flowchart 1 (Main System Flow), Flowchart 2 (CalculatePriority), Flowchart 3 (RunDispatch), as PDF and PNG |
| `pseudocode/` | Pseudocode for all six modules (PDF and TXT) |
| `algorithm/Algorithm_Design.pdf` | Step-by-step algorithms A to E |
| `screenshots/` | Screenshots of the repository, commit history and this README |
| `README.md` | This file |

## 4. Programming logic concepts demonstrated
- **Computational thinking:** decomposition, pattern recognition, abstraction, algorithm design
- **Variables, constants and data types:** Integer, String, Boolean
- **Decision structures:** IF / ELSE IF chains
- **Boolean logic:** AND conditions
- **Repetition structures:** WHILE and FOR EACH loops
- **Functions and modular design:** `isValidReport`, `CalculatePriority`, `RunDispatch`, `ConfirmCollection`, `GenerateDailySummary`
- **Problem decomposition:** six functional modules

## 5. Sustainable Development Goals
- **Main goal: SDG 11, Sustainable Cities and Communities** (target 11.6, waste management)
- **Supporting goal: SDG 3, Good Health and Well-being** (less disease risk from uncollected waste and blocked drains)

## 6. Open source and Digital Public Good
- The design is open so the public can check that priority decisions are fair.
- Councils with small budgets pay no licence fees, and other towns can reuse it.
- Students, volunteers and NGOs can contribute (for example translating SMS messages into Krio).
- It could become a **Digital Public Good**: relevant to the SDGs, openly licensed, documented, collects only a phone number, and designed to do no harm.

## 7. Impact on the Sierra Leone community
- **Problem solved:** no fair, transparent way to report and collect waste
- **Beneficiaries:** residents, market traders, ward officers, collection crews
- **Expected impact:** faster response to dangerous waste, fewer blocked drains, more trust through SMS updates
- **Sustainability:** low-cost SMS, simple rules officers can change, open documentation

## 8. How to read this project
1. Start with the report PDF (Section 3 explains the problem and solution).
2. Look at the flowcharts to see the logic visually.
3. Read the pseudocode and algorithm files for the detailed steps.
4. See Section 8 of the report for a worked example with expected outputs.

## 9. Licence
Released under the MIT Licence (add a `LICENSE` file to the repository using GitHub's "Add file > Create new file > LICENSE" template picker).

---
*Author: Abu Bakarr Bah (905006953), PROG101, Limkokwing University of Creative Technology, Sierra Leone.*
