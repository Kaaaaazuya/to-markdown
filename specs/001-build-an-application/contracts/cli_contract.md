# CLI Contract: excel-to-md

## Command Interface

### Base Command
```bash
excel-to-md [OPTIONS] INPUT_FILE
```

### Required Arguments
- `INPUT_FILE`: Path to Excel (.xlsx) file to convert

### Options

#### Output Configuration
- `--output-dir, -o PATH`: Output directory for Markdown files (default: current directory)
- `--output-name, -n NAME`: Base name for output files (default: input filename without extension)

#### Sheet Selection
- `--sheet, -s SHEET`: Specific sheet to convert (by name or index). Can be used multiple times for multiple sheets
- `--all-sheets, -a`: Convert all sheets (default behavior)
- `--list-sheets, -l`: List available sheets and exit

#### Conversion Options
- `--format FORMAT`: Markdown table format (default: "github")
  - `github`: GitHub-flavored Markdown tables
  - `simple`: Simple pipe-separated tables
- `--overwrite / --no-overwrite`: Overwrite existing files (default: prompt)

#### Behavior Control
- `--create-dirs / --no-create-dirs`: Create output directory if it doesn't exist (default: create)
- `--progress / --no-progress`: Show progress indicators (default: show)
- `--verbose, -v`: Verbose output
- `--quiet, -q`: Suppress non-error output

#### Standard Options
- `--help`: Show help message and exit
- `--version`: Show version and exit

## Usage Examples

### Convert entire workbook
```bash
excel-to-md data.xlsx
excel-to-md data.xlsx --output-dir ./output
```

### Convert specific sheet
```bash
excel-to-md data.xlsx --sheet "Sales Data"
excel-to-md data.xlsx --sheet 0  # First sheet by index
```

### Convert multiple specific sheets
```bash
excel-to-md data.xlsx --sheet "Sales" --sheet "Marketing" --output-dir reports/
```

### List available sheets
```bash
excel-to-md data.xlsx --list-sheets
```

### Advanced usage
```bash
excel-to-md financial.xlsx \
  --output-dir ./reports \
  --output-name quarterly_data \
  --sheet "Q1" --sheet "Q2" \
  --format github \
  --overwrite \
  --verbose
```

## Output Behavior

### Single Sheet Conversion
- Input: `data.xlsx` with sheet "Sales"
- Output: `data_Sales.md` or `{output-name}_Sales.md`

### Multiple Sheet Conversion
- Input: `data.xlsx` with sheets ["Sales", "Marketing", "Finance"]
- Output: 
  - `data_Sales.md`
  - `data_Marketing.md`
  - `data_Finance.md`

### All Sheets Conversion (default)
- Converts all sheets in the workbook
- Creates separate Markdown file for each sheet
- Empty sheets are skipped with warning message

## Exit Codes

- `0`: Success - all conversions completed
- `1`: General error (file not found, permission denied, etc.)
- `2`: Invalid command line arguments
- `3`: Conversion failed for some sheets (partial success)
- `4`: No sheets were successfully converted

## Error Messages

### Input Validation Errors
```
Error: File 'nonexistent.xlsx' not found
Error: File 'document.pdf' is not a valid Excel file (.xlsx required)
Error: Permission denied reading 'protected.xlsx'
Error: File 'huge.xlsx' exceeds maximum size limit (100MB)
```

### Sheet Selection Errors
```
Error: Sheet 'NonExistent' not found in workbook
Error: Sheet index 5 out of range (workbook has 3 sheets)
Warning: Sheet 'EmptySheet' is empty, skipping conversion
```

### Output Errors
```
Error: Output directory '/protected/' is not writable
Error: Cannot overwrite existing file 'output.md' (use --overwrite to force)
Warning: Created output directory './reports'
```

### Conversion Errors
```
Error: Failed to convert sheet 'CorruptedData': [Docling error message]
Warning: Sheet 'ComplexFormats' may have lost some formatting in conversion
```

## Progress Output

### With --progress (default)
```
Converting data.xlsx...
📊 Found 3 sheets: Sales, Marketing, Finance
🔄 Converting Sheet 1/3: Sales... ✅ Done (data_Sales.md)
🔄 Converting Sheet 2/3: Marketing... ✅ Done (data_Marketing.md)
🔄 Converting Sheet 3/3: Finance... ✅ Done (data_Finance.md)
✅ Conversion complete: 3 files created in ./output
```

### With --quiet
```
[Only error messages shown]
```

### With --verbose
```
Converting data.xlsx...
Input file: /path/to/data.xlsx (2.5MB)
Output directory: ./output (created)
📊 Found 3 sheets: Sales, Marketing, Finance
🔄 Converting Sheet 1/3: Sales (250 rows, 8 columns)
  ↳ Processing with Docling...
  ↳ Generating Markdown table...
  ↳ Writing to data_Sales.md... ✅ Done (15.2KB)
[... similar for other sheets ...]
✅ Conversion complete: 3 files created, 0 errors, processed in 2.3s
```

## JSON Output Format (for --format json)
```json
{
  "success": true,
  "input_file": "/path/to/data.xlsx",
  "output_directory": "./output",
  "sheets_processed": 3,
  "sheets_skipped": 0,
  "generated_files": [
    {
      "sheet_name": "Sales",
      "output_path": "./output/data_Sales.md",
      "rows": 250,
      "columns": 8,
      "file_size_bytes": 15534
    }
  ],
  "errors": [],
  "processing_time_seconds": 2.3
}
```