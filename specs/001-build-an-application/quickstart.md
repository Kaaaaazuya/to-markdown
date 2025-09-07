# Quickstart: Excel to Markdown Converter

## Installation

### Prerequisites
- Python 3.11 or higher
- uv (for virtual environment management)

### Install from Source
```bash
# Clone the repository
git clone <repository-url>
cd to-markdown

# Create and activate virtual environment with uv
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in development mode
uv pip install -e .

# Verify installation
excel-to-md --version
```

### Install from PyPI (Future)
```bash
uv pip install excel-to-markdown
excel-to-md --version
```

## Quick Start Examples

### 1. Convert Entire Workbook
Convert all sheets from an Excel file to separate Markdown files:

```bash
# Basic conversion
excel-to-md sample.xlsx

# With custom output directory
excel-to-md sample.xlsx --output-dir ./reports

# Expected output files:
# - sample_Sheet1.md
# - sample_Sheet2.md
# - sample_Summary.md
```

### 2. Convert Specific Sheet
Convert only one sheet by name or index:

```bash
# By sheet name
excel-to-md financial.xlsx --sheet "Q1 Revenue"

# By sheet index (0-based)
excel-to-md financial.xlsx --sheet 0

# Expected output: financial_Q1_Revenue.md
```

### 3. List Available Sheets
Check what sheets are available before conversion:

```bash
excel-to-md data.xlsx --list-sheets

# Example output:
# Available sheets in data.xlsx:
# 0: Sales Data (150 rows, 8 columns)
# 1: Marketing (75 rows, 5 columns)
# 2: Summary (10 rows, 3 columns)
```

### 4. Multiple Sheet Selection
Convert several specific sheets:

```bash
excel-to-md quarterly.xlsx \
  --sheet "Q1" \
  --sheet "Q2" \
  --output-dir ./quarterly-reports \
  --output-name 2024_data
  
# Expected output files:
# - ./quarterly-reports/2024_data_Q1.md
# - ./quarterly-reports/2024_data_Q2.md
```

## Sample Output

### Input Excel Sheet
| Product | Price | Sales | Region |
|---------|-------|-------|--------|
| Widget A | $15.99 | 150 | North |
| Widget B | $22.50 | 89 | South |
| Widget C | $18.75 | 220 | East |

### Generated Markdown Output (`sample_Products.md`)
```markdown
| Product | Price | Sales | Region |
|---------|-------|-------|--------|
| Widget A | $15.99 | 150 | North |
| Widget B | $22.50 | 89 | South |
| Widget C | $18.75 | 220 | East |
```

## Command Reference

### Essential Commands

#### Help and Information
```bash
excel-to-md --help           # Show all options
excel-to-md --version        # Show version
excel-to-md file.xlsx -l     # List sheets
```

#### Basic Conversion
```bash
excel-to-md input.xlsx                    # Convert all sheets
excel-to-md input.xlsx -o output/         # Custom output directory
excel-to-md input.xlsx -s "Sheet1"        # Convert specific sheet
excel-to-md input.xlsx -a                 # Convert all sheets (explicit)
```

#### Advanced Options
```bash
excel-to-md input.xlsx -v                 # Verbose output
excel-to-md input.xlsx -q                 # Quiet mode
excel-to-md input.xlsx --overwrite        # Overwrite existing files
excel-to-md input.xlsx --no-create-dirs   # Don't create output directories
```

## Integration Testing Scenarios

### Test Scenario 1: Single Sheet Conversion
**Given:** Excel file with one sheet "Sales Data"
**When:** `excel-to-md test.xlsx`
**Then:** File `test_Sales_Data.md` is created with correct table format

**Validation Steps:**
1. Output file exists and is readable
2. Markdown contains valid table syntax
3. All rows and columns from Excel are present
4. No data corruption or formatting issues

### Test Scenario 2: Multi-Sheet Selection
**Given:** Excel file with sheets ["Revenue", "Expenses", "Profit"]
**When:** `excel-to-md budget.xlsx --sheet Revenue --sheet Profit -o reports/`
**Then:** Two files created: `reports/budget_Revenue.md` and `reports/budget_Profit.md`

**Validation Steps:**
1. Only selected sheets are converted
2. Output directory is created if it doesn't exist
3. File names follow naming convention
4. Expenses sheet is not converted

### Test Scenario 3: Error Handling
**Given:** Non-existent Excel file
**When:** `excel-to-md missing.xlsx`
**Then:** Error message displayed, exit code 1

**Validation Steps:**
1. Clear error message about file not found
2. No output files created
3. Proper exit code returned
4. No stack traces in normal operation

### Test Scenario 4: Git Diff Compatibility
**Given:** Excel file converted to Markdown
**When:** Excel data is modified and reconverted
**Then:** Git diff shows meaningful line-by-line changes

**Validation Steps:**
1. Initial conversion creates baseline files
2. Modified data produces changed Markdown
3. Git diff highlights only actual data changes
4. Table structure remains consistent between conversions

## Troubleshooting

### Common Issues

#### Permission Errors
```bash
Error: Permission denied reading 'protected.xlsx'
# Solution: Check file permissions or run with appropriate access
```

#### Invalid File Format
```bash
Error: File 'document.csv' is not a valid Excel file (.xlsx required)
# Solution: Ensure input file is .xlsx format
```

#### Sheet Not Found
```bash
Error: Sheet 'MissingSheet' not found in workbook
# Solution: Use --list-sheets to see available sheets
```

#### Output Directory Issues
```bash
Error: Output directory '/protected/' is not writable
# Solution: Choose writable directory or check permissions
```

### Getting Help
- Use `excel-to-md --help` for complete option reference
- Use `--verbose` flag to see detailed processing information
- Check exit codes for programmatic usage
- Report issues with sample files and full command used

## Development and Testing

### Running Tests
```bash
# Install development dependencies
uv pip install -e ".[dev]"

# Run test suite
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=src --cov-report=html
```

### Sample Test Files
The repository includes sample Excel files for testing:
- `tests/fixtures/simple.xlsx` - Basic single sheet
- `tests/fixtures/multi_sheet.xlsx` - Multiple sheets
- `tests/fixtures/complex.xlsx` - Complex formatting and data types