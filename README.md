# Unlocking Societal Trends in Aadhaar Enrolment and Updates

## Project Overview
As Aadhaar nears universal coverage in India, the challenge shifts from **Identity Creation** to **Identity Lifecycle Management**. This project analyzes millions of records across Enrolment, Demographic, and Biometric datasets to identify patterns of digital maturation and gaps in welfare compliance.

## Tech Stack & Methodology
- **Language:** Python
- **Package Manager:** [uv](https://github.com/astral-sh/uv)
- **Data Engineering:** Pandas, Glob
- **Visualization:** Matplotlib, Seaborn

### Data Cleaning Highlights
- **Geospatial Mapping:** Resolved variations like `WEST BANGAL` and `ORISSA` into a standardized valid list of 36 States/UTs.
- **Integrity Checks:** Implemented Regex filters to remove numeric-only artifacts from geographic columns.
- **Consolidation:** Merged 12 CSV partitions (4 Biometric, 5 Demographic, 3 Enrolment) into a unified 3-tier data architecture.
- **De-duplication:** The source files contain repeated rows, some within a single file and some across partitions. Left in, they would inflate every total. Identical rows (every column, counts included, the same) are counted, dropped, and re-checked to confirm none remain. Most biometric and enrolment duplicates sit inside single files. Only the demographic data has a large share repeated across files.

| Dataset     | Raw rows  | Duplicates removed | Rows after cleaning |
|-------------|-----------|--------------------|---------------------|
| Biometric   | 1,861,108 | 95,343             | 1,764,114           |
| Demographic | 2,071,700 | 473,908 (~23%)     | 1,596,163           |
| Enrolment   | 1,006,029 | 23,473             | 982,133             |

*"Rows after cleaning" also excludes rows dropped by the state validation step. All 36 States/UTs remain in every dataset.*

## Key Analyses
1. **Digital vs. Physical Maturity:** Comparing Demographic (voluntary) vs. Biometric (mandatory) updates.
2. **Child Compliance Gap:** Tracking the transition of infants (0-5) to the Mandatory Biometric Update (5-17) phase.
3. **Temporal Trends:** Mapping surges in digital adoption for the adult population.

## Key Findings
All figures below are computed on the de-duplicated data.

### 1. Biometric updates outnumber demographic updates ~1.9 : 1
| Update type | Total (age 5+) |
|-------------|----------------|
| Biometric   | 68,221,645     |
| Demographic | 36,589,165     |

Mandatory biometric refreshes, not voluntary demographic changes (address, mobile), drive most update traffic. Chart: `demo_vs_bio.png`.

### 2. Child biometric compliance varies sharply by state
Nationally there were **33.4M** biometric updates for ages 5-17 against **3.47M** enrolments for ages 0-5. The update-to-enrolment ratio by state:

| Highest ratio |       | Lowest ratio |       |
|---------------|-------|--------------|-------|
| Manipur       | 32.19 | Ladakh       | 5.91  |
| Andaman & Nicobar Islands | 30.23 | Assam | 4.16 |
| Arunachal Pradesh | 21.50 | West Bengal | 3.78 |
| Mizoram       | 20.96 | Meghalaya    | 1.70  |
| Chandigarh    | 20.48 | Dadra & Nagar Haveli and Daman & Diu | 1.10 |

Meghalaya and Dadra & Nagar Haveli and Daman & Diu have the lowest ratios, which suggests possible gaps in Mandatory Biometric Update (MBU) coverage. Chart: `child_compliance.png` (top 10 states).

### 3. Adult demographic updates surged in late 2025
Monthly adult (17+) demographic updates:

| Month | Updates | | Month | Updates |
|-------|---------|-|-------|---------|
| Mar 2025 | 7,468,265 | | Aug 2025 | 0 *(no data)* |
| Apr 2025 | 786,863 | | Sep 2025 | 5,340,815 |
| May 2025 | 816,557 | | Oct 2025 | 3,465,594 |
| Jun 2025 | 918,041 | | Nov 2025 | 6,465,572 |
| Jul 2025 | 1,315,305 | | Dec 2025 | 6,415,666 |

After a high March and a quiet April–July (under 1.4M a month), volumes rose to between 3.5M and 6.5M a month from September onward. **August 2025 has no records** in the dataset, so it is a gap in the data, not a real drop to zero. Chart: `adult_trend.png`.

## Getting Started

### Prerequisites
Ensure you have Python 3.9+ installed.
### Installation
You can set up the environment using either the traditional `pip` method or the ultra-fast `uv` method.

#### Option A: Using pip (Standard)
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/aadhaar-analysis.git
   cd aadhaar-analysis
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
#### Option B: Using uv (Fastest)
If you have [uv](https://github.com/astral-sh/uv) installed:
1. Clone the repository and sync dependencies:
   ```bash
   git clone https://github.com/yourusername/aadhaar-analysis.git
   cd aadhaar-analysis
   uv sync
   ```

### Running the Analysis
Once installed, run the main script to generate the insights and charts:
```bash
# Using pip
python main.py

# Using uv
uv run main.py
```

