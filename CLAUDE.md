# to-markdown Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-09-07

## Active Technologies
- Python 3.11 with uv for environment management
- Click for CLI framework
- Docling for Excel to Markdown conversion (primary)
- MarkItDown as fallback conversion option
- pytest for testing with TDD approach

## Project Structure
```
src/
├── excel_to_md/
│   ├── __init__.py
│   ├── cli.py          # Click CLI interface
│   ├── converter.py    # Docling integration
│   └── utils.py        # File handling utilities
tests/
├── fixtures/           # Sample Excel files
├── test_cli.py
├── test_converter.py
└── test_integration.py
pyproject.toml          # uv project configuration
```

## Commands
- `excel-to-md INPUT_FILE`: Convert Excel file to Markdown
- `excel-to-md --list-sheets FILE`: List available sheets
- `excel-to-md --sheet SHEET INPUT_FILE`: Convert specific sheet
- `excel-to-md --output-dir DIR INPUT_FILE`: Set output directory

## Code Style
- Follow TDD: Write failing tests first, then implement
- Use Click for all CLI interfaces with proper help text
- Implement structured logging for conversion progress
- Generate Git-compatible Markdown table output
- Support both sheet name and index selection

## Testing Strategy
- Real Excel files in tests/fixtures/ for integration tests
- CLI contract tests for argument parsing and help text
- Full file conversion workflows with sample data
- No mocks for file I/O - use actual file system operations

## Recent Changes
- 001-build-an-application: Added Excel to Markdown converter with Docling backend

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->