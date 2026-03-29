# Topsis-Kartikey-102317002

A Python package for implementing **TOPSIS** (Technique for Order of Preference by Similarity to Ideal Solution) for multi-criteria decision analysis.

## What is TOPSIS?

TOPSIS is a multi-criteria decision analysis method that helps in ranking alternatives based on their closeness to the ideal solution. It is widely used in decision-making scenarios where multiple conflicting criteria need to be considered.

## Installation

You can install the package using pip:

```bash
pip install topsis-kartikey-102317002
```

## Usage

### Command Line

After installation, you can use the `topsis` command directly from the terminal:

```bash
topsis <InputDataFile> <Weights> <Impacts> <OutputResultFileName>
```

**Example:**
```bash
topsis data.csv "1,1,1,1,1" "+,+,-,+,+" output.csv
```

### Python Script

You can also use it in your Python code:

```python
from topsis_kartikey_102317002 import topsis

topsis('data.csv', '1,1,1,1,1', '+,+,-,+,+', 'output.csv')
```

## Input File Format

The input CSV file should have the following structure:

- **First column**: Names of alternatives (e.g., Fund Name, Model Name)
- **Remaining columns**: Numeric criteria values

**Example (data.csv):**
```
Fund Name,P1,P2,P3,P4,P5
M1,0.84,0.71,6.7,42.1,12.59
M2,0.91,0.83,7.0,31.7,10.11
M3,0.79,0.62,4.8,46.7,13.23
```

## Parameters

- **InputDataFile**: Path to the input CSV file
- **Weights**: Comma-separated weights for each criterion (e.g., `"1,1,1,1,1"`)
- **Impacts**: Comma-separated impacts for each criterion, either `'+'` (beneficial) or `'-'` (non-beneficial)
- **OutputResultFileName**: Path for the output CSV file

## Output

The output CSV file will contain:
- All original columns
- **Topsis Score**: Calculated TOPSIS score for each alternative
- **Rank**: Ranking based on TOPSIS score (1 is best)

**Example Output:**
```
Fund Name,P1,P2,P3,P4,P5,Topsis Score,Rank
M1,0.84,0.71,6.7,42.1,12.59,0.5342,3
M2,0.91,0.83,7.0,31.7,10.11,0.4821,5
...
```

## Requirements

- Python >= 3.6
- pandas >= 1.0.0
- numpy >= 1.18.0

## Validations

The package performs the following validations:
- Input file must have at least 3 columns
- Columns from 2nd to last must contain only numeric values
- Number of weights must equal number of criteria
- Number of impacts must equal number of criteria
- Impacts must be either `'+'` or `'-'`

## How TOPSIS Works

1. **Normalize** the decision matrix
2. **Apply weights** to the normalized matrix
3. Determine the **ideal best** and **ideal worst** solutions
4. Calculate **distances** of each alternative from ideal best and worst
5. Compute the **TOPSIS score** (closeness to ideal solution)
6. **Rank** alternatives based on their scores

## Author

**Kartikey**  
Roll Number: 102317002

## License

MIT License
