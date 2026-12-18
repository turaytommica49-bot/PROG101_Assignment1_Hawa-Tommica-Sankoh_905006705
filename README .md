# ClinicStock SL

**A Community Health Clinic Medicine Stock Monitoring and Alert System**

- **Course:** PROG101 – Principles of Programming Logic and Design
- **Assignment:** Assignment 1 – Designing Logical Solutions for Sierra Leone Community Challenges
- **Institution:** Limkokwing University of Creative Technology, Sierra Leone
- **Student:** [YOUR FULL NAME]
- **Student ID:** [YOUR STUDENT ID]
- **Examiner:** Elijah Fullah

> This project is a **logical design only**. No source code is written, as required by the assignment. The solution is expressed through algorithms, pseudocode, flowcharts and modular design.

---

## 1. The Problem

Many community health clinics in Sierra Leone track medicine stock with handwritten registers. This causes:

- **Stock-outs:** essential medicines run out before new supplies are requested.
- **Wastage:** medicines expire unnoticed and may even be dispensed.
- **Wasted staff time:** manual counting and calculation.

**Who is affected:** patients (especially children, pregnant women and the elderly), clinic staff, district health teams and the Ministry of Health.

## 2. The Proposed Solution

ClinicStock SL is a simple menu-driven system design that lets a clinic worker:

1. Receive stock
2. Dispense medicine
3. Check the status of one medicine
4. Generate an alert report
5. Exit

Every medicine is classified automatically as **OK, LOW, CRITICAL, EXPIRING SOON or EXPIRED**. Expired medicine cannot be dispensed, and the system refuses to dispense more than is in stock.

| Constant | Value | Meaning |
|---|---|---|
| `REORDER_LEVEL` | 20 | At or below = LOW |
| `CRITICAL_LEVEL` | 10 | At or below = CRITICAL |
| `EXPIRY_WARNING_DAYS` | 90 | At or below = EXPIRING SOON |

## 3. Programming Logic Concepts Used

- Computational thinking (decomposition, pattern recognition, abstraction, algorithms)
- Variables, constants and data types
- Decision structures (IF / ELSE IF / ELSE)
- Boolean logic (AND, OR)
- Repetition structures (WHILE, FOR)
- Functions: `IsValidQuantity`, `FindMedicine`, `ClassifyStock`
- Modules: `Main`, `ReceiveStock`, `DispenseMedicine`, `CheckStockStatus`, `GenerateAlertReport`

## 4. Repository Contents

```
PROG101_Assignment1_StudentName_StudentID/
├── README.md
├── Report/
│   └── PROG101_Assignment1_Report.docx
├── Flowcharts/
│   ├── Flowchart1_Main_Menu.png
│   ├── Flowchart2_Dispense_Medicine.png
│   ├── Flowchart3_ClassifyStock.png
│   └── (Flowgorithm .fprg source files)
└── Pseudocode/
    └── clinicstock_pseudocode.txt
```

## 5. Sustainable Development Goals

| SDG | How the project supports it |
|---|---|
| **SDG 3: Good Health and Well-being** | Improves access to essential medicines |
| **SDG 9: Industry, Innovation and Infrastructure** | Low-cost, offline-friendly digital innovation |
| **SDG 12: Responsible Consumption and Production** | Reduces medicine wastage from expiry |

## 6. Open Source and Digital Public Good

- **Open Source:** no licence cost, adaptable to local needs, builds local developer skills, and avoids vendor lock-in. The community can contribute translations (Krio, Mende), medicine lists, SMS alerts and bug fixes.
- **Digital Public Good:** open licence, open data formats (CSV), no patient personal data stored, clear documentation, and potential to work alongside health DPGs such as DHIS2.

## 7. Expected Output Examples

| Input | Expected output |
|---|---|
| Dispense 20 Paracetamol (stock 120) | Dispensed, new stock 100, status OK |
| Dispense 30 Amoxicillin (stock 18) | Insufficient stock. Available: 18 |
| Dispense 5 ORS (stock 8) | New stock 3, ALERT: CRITICAL |
| Dispense expired Zinc | Blocked: medicine is expired |
| Dispense -4 | Error: invalid quantity |

## 8. How to View the Flowcharts

The flowcharts were created in [Flowgorithm](http://www.flowgorithm.org). Open the `.fprg` files in Flowgorithm to view or run them, or view the exported `.png` images in the `Flowcharts` folder.

## 9. Version Control

This project uses Git and GitHub with regular commits showing progress, for example: project setup, problem analysis, algorithm, pseudocode, each flowchart, report, and final submission.

## 10. License

Proposed licence: MIT (open source). Add a `LICENSE` file if you choose to publish under it.

## 11. Academic Integrity

This is individual work prepared for PROG101 and follows the university's academic policies.
