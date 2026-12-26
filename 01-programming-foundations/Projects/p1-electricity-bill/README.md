# P1 — Smart Electricity Bill Calculator

**From Zero to Agentic AI — One-Year Diploma**  
**Stage 1 · Individual Capstone Project**

## Project overview

A beginner-friendly Python billing application that converts meter readings into a transparent, slab-wise electricity bill. The project uses a text-based console dashboard so it stays within the course's Python fundamentals and does not require external libraries.

## Deliverables

- `p1_bill_calculator.ipynb` — complete, sequenced Jupyter Notebook with functions, validation, slab calculations, test cases and interactive dashboard.
- `README.md` — project guide, calculation rules and sample runs.
- `screenshots/` — genuine screenshots from local program runs, documenting validation, customer bills and the final multi-customer summary.

## Requirements

- Python 3.10+ or a compatible Python 3 notebook kernel.
- Jupyter Notebook or Visual Studio Code with the Jupyter extension.
- No third-party Python packages.

## Run the project

1. Open `p1_bill_calculator.ipynb`.
2. Select a Python 3 kernel.
3. Run the notebook cells from top to bottom.
4. Confirm the calculation checks pass.
5. Run the final cell and enter customer details and meter readings.
6. Enter `y` to calculate another customer's bill or `n` to finish and view the summary.

## Practice tariff

| Slab | Units | Rate |
|---|---:|---:|
| 1 | 1–100 | Rs. 16/unit |
| 2 | 101–200 | Rs. 22/unit |
| 3 | 201–300 | Rs. 27/unit |
| 4 | 301–400 | Rs. 32/unit |
| 5 | 401+ | Rs. 38/unit |

- Fixed charges: Rs. 150
- Sales tax: 18% of (energy charges + fixed charges)
- Late surcharge: 10% of energy charges
- Pay after due date: payable within due date + late surcharge

**Note:** These are practice rates from the assignment brief, not an official electricity tariff.

## Sample run 1 — 250 units

Previous reading: 1,000  
Current reading: 1,250  
Units consumed: 250

| Slab | Calculation | Amount |
|---|---:|---:|
| 1 | 100 × 16 | Rs. 1,600.00 |
| 2 | 100 × 22 | Rs. 2,200.00 |
| 3 | 50 × 27 | Rs. 1,350.00 |
| **Energy charges** | | **Rs. 5,150.00** |
| Fixed charges | | Rs. 150.00 |
| Sales tax | 18% × 5,300 | Rs. 954.00 |
| **Payable within due date** | | **Rs. 6,254.00** |
| Late surcharge | 10% × 5,150 | Rs. 515.00 |
| **Payable after due date** | | **Rs. 6,769.00** |

Next-slab tip: 51 more units reach slab 4 (301 units).

## Sample run 2 — 100 units

Previous reading: 4,500  
Current reading: 4,600  
Units consumed: 100

| Item | Calculation | Amount |
|---|---:|---:|
| Energy charges | 100 × 16 | Rs. 1,600.00 |
| Fixed charges | | Rs. 150.00 |
| Sales tax | 18% × 1,750 | Rs. 315.00 |
| **Payable within due date** | | **Rs. 2,065.00** |
| Late surcharge | 10% × 1,600 | Rs. 160.00 |
| **Payable after due date** | | **Rs. 2,225.00** |

Next-slab tip: 1 more unit enters slab 2 (101 units).

## Project structure

```text
p1-electricity-bill/
├── p1_bill_calculator.ipynb
├── README.md
└── screenshots/
    ├── 01-meter-validation-and-customer-bill.png
    ├── 02-input-validation-and-final-summary.png
    └── README.md
```

## Functions used

| Function | Responsibility |
|---|---|
| `show_dashboard()` | Displays the calculator heading |
| `get_customer_name()` | Validates the customer name |
| `get_non_negative_integer()` | Validates whole-number input |
| `get_meter_readings()` | Collects valid meter readings |
| `units_used()` | Calculates consumed units |
| `slab_charges()` | Calculates progressive slab charges |
| `calculate_bill()` | Calculates fixed charges, tax and payable amounts |
| `print_next_slab_tip()` | Shows the next-slab threshold |
| `print_bill()` | Displays an individual customer bill |
| `run_calculator()` | Handles multiple customers and final summary |

## Course concepts demonstrated

Variables, arithmetic, comparisons, `if / elif / else`, `while` loops, string methods, f-strings, functions, parameters, return values and docstrings.

## Automated calculation tests

Run the **Calculation checks** cell after defining the project functions. It checks 11 progressive-slab values: 0, 100, 101, 200, 201, 250, 300, 301, 400, 401 and 450 units, plus five meter-reading subtraction cases and complete bill totals for 250 and 450 units.

The test cell uses Python `assert` statements and no third-party testing package.

## Manual test plan

Run these through the interactive dashboard as well:

| Test | Input / action | Expected result |
|---|---|---|
| Empty customer name | Press Enter without a name | Ask again; do not accept blank name |
| Non-numeric reading | Enter `abc` | Show validation message and ask again |
| Decimal reading | Enter `100.5` | Reject; whole numbers only |
| Negative reading | Enter `-1` | Reject; non-negative whole numbers only |
| Current below previous | Previous `500`, current `499` | Reject current reading and ask again |
| Zero units | Previous `1000`, current `1000` | Zero energy charges; fixed charges and tax still apply |
| Multiple customers | Complete one bill, enter `y`, complete another, enter `n` | Both bills processed; summary counts both |
| Invalid continue choice | Enter something other than `y` or `n` | Ask for `y` or `n` again |
| Highest bill | Enter two customers with different bills | Summary names the customer with the larger within-due-date amount |

## Test completion checklist

- [x] Automated slab boundary/range assertions added to the notebook.
- [x] Meter-reading subtraction assertions added.
- [x] Full 250-unit and 450-unit bill assertions added.
- [x] Learner reports completing the project test runs locally.
- [x] Two genuine program-run screenshots uploaded and reviewed.
- [ ] Re-run the expanded notebook test cell after pulling any later notebook changes and confirm the PASS output is visible.

## Screenshots

The following screenshots were captured from the local program run:

### 1. Meter validation and customer bill

Shows the program rejecting a current meter reading lower than the previous reading, then displaying Ali's completed bill for 272 units, including slab-wise charges, tax, late surcharge and the next-slab tip.

![Meter validation and customer bill](screenshots/01-meter-validation-and-customer-bill.png)

### 2. Input validation and final billing summary

Shows repeated invalid whole-number input messages, Ahmad's completed 337-unit bill, and the final summary for two customers with 609 total units. The summary identifies Ahmad as the highest-bill customer.

![Input validation and final billing summary](screenshots/02-input-validation-and-final-summary.png)

## Assignment milestones

- **M1 — Calculation works:** readings, validation, slab breakdown, tax and both payable amounts.
- **M2 — Clean and complete:** documented functions, multiple customers, summary, next-slab tip and README with two sample runs.

## Submission checklist

- [x] Run the project tests locally (learner-confirmed).
- [x] Capture and upload the program-run screenshots.
- [x] Push this project folder and screenshots to GitHub.
- [x] Prepare the LinkedIn project post and tag Muhammad Ramzan and MRS.
- [x] Submit the GitHub folder URL and LinkedIn post URL through the MRS LMS.

Do not mark the LMS assignment submitted until the submission is actually completed.
