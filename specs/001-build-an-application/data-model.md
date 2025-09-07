# Data Model: Excel to Markdown Converter

## Core Entities

### ExcelFile
**Purpose:** Represents input Excel file with metadata and validation
**Attributes:**
- `file_path`: Path to the Excel file
- `exists`: Boolean indicating file existence
- `readable`: Boolean indicating read permissions
- `size_bytes`: File size for validation
- `sheets`: List of available sheet names
- `format_valid`: Boolean indicating .xlsx format

**Validation Rules:**
- File must exist and be readable
- File extension must be .xlsx
- File size must be > 0 bytes and < 100MB (configurable limit)
- Must contain at least one worksheet

**State Transitions:**
- Unvalidated → Validated (via validation process)
- Validated → Processed (after successful parsing)

### Worksheet
**Purpose:** Represents individual sheet within Excel file
**Attributes:**
- `name`: Sheet name as string
- `index`: Zero-based position in workbook
- `row_count`: Number of data rows
- `column_count`: Number of data columns
- `has_data`: Boolean indicating non-empty content
- `table_data`: Structured representation of cell data

**Validation Rules:**
- Sheet name must be non-empty string
- Index must be >= 0 and < total sheet count
- Empty sheets are valid but flagged with has_data=False

**Relationships:**
- Belongs to one ExcelFile
- Can be converted to one MarkdownFile

### MarkdownFile
**Purpose:** Represents output Markdown file with conversion metadata
**Attributes:**
- `output_path`: Target file path for Markdown output
- `source_sheet`: Reference to source Worksheet
- `table_content`: Generated Markdown table content
- `creation_time`: Timestamp of conversion
- `git_friendly`: Boolean indicating diff compatibility

**Validation Rules:**
- Output path must be writable directory
- Markdown content must be valid table format
- File naming must follow convention: {base_name}_{sheet_name}.md

**Relationships:**
- Generated from one Worksheet
- Part of ConversionResult collection

### ConversionRequest
**Purpose:** Encapsulates user input and conversion parameters
**Attributes:**
- `input_file_path`: Path to source Excel file
- `output_directory`: Target directory for Markdown files
- `selected_sheets`: List of sheet names/indices to convert (optional)
- `output_format`: Markdown table format preferences
- `overwrite_existing`: Boolean for file overwrite behavior

**Validation Rules:**
- Input file path must be valid Excel file
- Output directory must be creatable/writable
- Selected sheets (if specified) must exist in source file
- Sheet selection can be by name or index

### ConversionResult
**Purpose:** Contains results and metadata from conversion process
**Attributes:**
- `success`: Boolean indicating overall success
- `generated_files`: List of created MarkdownFile objects
- `errors`: List of error messages for failed conversions
- `processing_time`: Duration of conversion process
- `sheets_processed`: Count of successfully converted sheets
- `sheets_skipped`: Count of sheets not converted (with reasons)

**State Transitions:**
- Pending → In Progress → Complete (success/failure)
- Can transition to Partial Success (some sheets failed)

## Data Flow Relationships

```
ConversionRequest
    ↓
ExcelFile (validation)
    ↓
Worksheet[] (sheet discovery/selection)
    ↓
Docling Processing
    ↓
MarkdownFile[] (generation)
    ↓
ConversionResult (summary)
```

## Error Handling Model

### ValidationError
**Purpose:** Represents input validation failures
**Attributes:**
- `error_type`: Category (file_not_found, invalid_format, permission_denied)
- `message`: Human-readable error description
- `field`: Specific field that failed validation
- `suggested_action`: Guidance for user to resolve error

### ConversionError
**Purpose:** Represents processing failures during conversion
**Attributes:**
- `sheet_name`: Sheet being processed when error occurred
- `error_type`: Category (parsing_error, docling_failure, output_error)
- `message`: Technical error description
- `recoverable`: Boolean indicating if retry might succeed

## Configuration Model

### ConverterConfig
**Purpose:** Contains configuration settings for conversion behavior
**Attributes:**
- `max_file_size_mb`: Maximum allowed Excel file size
- `output_format`: Markdown table format options
- `create_output_dir`: Boolean for auto-creating output directories
- `overwrite_policy`: Behavior when output files exist (overwrite/skip/rename)
- `progress_reporting`: Enable/disable progress indicators
- `log_level`: Logging verbosity level

**Default Values:**
- `max_file_size_mb`: 100
- `output_format`: "github" (GitHub-flavored Markdown tables)
- `create_output_dir`: True
- `overwrite_policy`: "prompt" (ask user)
- `progress_reporting`: True
- `log_level`: "INFO"