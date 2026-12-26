# P1 — Smart Electricity Bill Calculator

**From Zero to Agentic AI — One-Year Diploma**  
**Stage 1 · Individual Capstone Project**

## Project overview

A beginner-friendly Python billing application that converts meter readings into a transparent, slab-wise electricity bill. The project uses a text-based console dashboard so it stays within the course's Python fundamentals and does not require external libraries.

## Deliverables

- `p1_bill_calculator.ipynb` — complete, sequenced Jupyter Notebook with functions, validation, slab calculations, test cases and interactive dashboard.
- `README.md` — project guide, calculation rules and sample runs.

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

## Testing checklist

- [x] 0 units
- [x] 100 units
- [x] 101 units
- [x] 250 units
- [x] 450 units
- [x] 250-unit tax and payable amounts
- [ ] Interactive multi-customer run completed by learner
- [ ] Screenshot added after running the notebook

## Assignment milestones

- **M1 — Calculation works:** readings, validation, slab breakdown, tax and both payable amounts.
- **M2 — Clean and complete:** documented functions, multiple customers, summary, next-slab tip and README with two sample runs.

## Submission checklist

- [ ] Run all notebook cells and ensure outputs are visible.
- [ ] Capture a screenshot of a completed bill/dashboard and add it to this folder.
- [ ] Push this project folder to GitHub.
- [ ] Prepare the LinkedIn project post and tag Muhammad Ramzan and MRS.
- [ ] Submit the GitHub folder URL and LinkedIn post URL through the MRS LMS.

Do not mark the LMS assignment submitted until the submission is actually completed.
