# Research: Excel to Markdown Converter

## Conversion Backend Decision

### Decision: Docling (Primary) with MarkItDown (Fallback Option)

### Rationale:
Docling provides superior table structure preservation which is critical for Git-diff friendly output. The "preserve table structure" requirement from the specification is best served by Docling's AI-powered document understanding, which produces "perfect, clean Markdown tables" compared to MarkItDown's basic text scraping that "loses format."

### Alternatives Considered:

**Microsoft MarkItDown:**
- **Pros:** Faster processing, simpler installation (pip install markitdown), lightweight
- **Cons:** Poor table formatting, limited multi-sheet control, inconsistent structure
- **Use case:** Speed-focused batch operations where formatting is less critical

**Direct libraries (openpyxl + custom conversion):**
- **Pros:** Full control over conversion logic, no external dependencies
- **Cons:** Significant development effort, need to handle edge cases manually
- **Rejected:** Reinventing existing solutions contradicts constitution's simplicity principle

## CLI Framework Decision

### Decision: Click

### Rationale:
Click provides the most Pythonic CLI development experience with excellent argument parsing, help generation, and command organization. It's the de facto standard for Python CLI applications.

### Alternatives Considered:

**argparse (stdlib):**
- **Pros:** No external dependencies, built-in
- **Cons:** More verbose, less elegant API, harder to extend
- **Rejected:** Click's developer experience significantly outweighs dependency cost

**typer:**
- **Pros:** Modern type hints approach, FastAPI-style syntax
- **Cons:** Newer library, less mature ecosystem, adds complexity for simple CLI
- **Rejected:** Click is more established and sufficient for our needs

## Excel Reading Strategy

### Decision: Use Docling's built-in Excel handling

### Rationale:
Docling internally handles Excel file parsing and provides structured access to sheet data through TableItem objects. Using Docling's parsing eliminates the need for separate Excel reading dependencies while ensuring consistency with the conversion process.

### Alternatives Considered:

**openpyxl + separate conversion:**
- **Pros:** Direct control over Excel parsing, familiar API
- **Cons:** Duplicate parsing effort (Docling would re-parse), complexity
- **Rejected:** Violates DRY principle and adds unnecessary complexity

**pandas + Excel reading:**
- **Pros:** Powerful data manipulation, familiar to data scientists
- **Cons:** Heavy dependency, overkill for file conversion, memory intensive
- **Rejected:** Contradicts constitution's simplicity principle

## Multi-Sheet Handling Strategy

### Decision: Individual sheet processing with TableItem objects

### Rationale:
Docling's recent addition of the `page_no` parameter and internal TableItem differentiation allows selective sheet processing. This enables the required CLI functionality for sheet selection while maintaining efficient processing.

### Implementation Approach:
1. Use Docling's `convert()` to parse entire Excel file
2. Access individual sheets through `TableItem` objects with `page_no` filtering
3. Provide CLI options for "all sheets" or specific sheet selection
4. Generate separate Markdown files per sheet when processing multiple sheets

## File Structure and Output Strategy

### Decision: Separate Markdown file per sheet

### Rationale:
Git-diff compatibility is best served by separate files that can be independently tracked. This allows for granular version control and easier review of changes to specific sheets.

### File Naming Convention:
- Single sheet: `{output_name}.md`
- Multiple sheets: `{output_name}_{sheet_name}.md`
- All sheets: Create directory with individual sheet files

## Error Handling Strategy

### Decision: Comprehensive validation with structured logging

### Rationale:
CLI tools require clear error messages and graceful failure handling. Structured logging enables debugging while maintaining user-friendly error reporting.

### Error Categories:
1. **Input Validation:** File existence, format verification, permission checks
2. **Processing Errors:** Docling conversion failures, sheet access errors
3. **Output Errors:** Directory creation, file writing, permission issues
4. **Usage Errors:** Invalid CLI arguments, missing required parameters

## Performance Considerations

### Decision: Accept Docling's slower processing for quality benefits

### Rationale:
The specification prioritizes "Git diff and review workflows" compatibility over processing speed. Quality table preservation is more valuable than fast conversion for the target use case.

### Mitigation Strategies:
1. Implement progress indicators for user feedback
2. Support parallel processing for multiple input files
3. Provide verbose/quiet modes for different use cases
4. Cache conversion results where appropriate

## Testing Strategy

### Decision: Real file-based integration tests with TDD approach

### Rationale:
Constitution requires real dependencies (no mocks) and TDD cycle. Excel file conversion is best tested with actual Excel files to ensure format compatibility and edge case handling.

### Test Categories:
1. **Contract Tests:** CLI interface, argument parsing, help text
2. **Integration Tests:** Full file conversion workflows with sample Excel files
3. **Unit Tests:** Individual utility functions, error handling logic
4. **E2E Tests:** Complete CLI command execution with file system operations

## Development Environment Decision

### Decision: uv for virtual environment management

### Rationale:
Specified in the requirements. uv provides fast, reliable Python environment management with better performance than traditional venv/pip combinations.

### Project Structure:
```
pyproject.toml          # uv project configuration
src/
├── excel_to_md/
│   ├── __init__.py
│   ├── cli.py          # Click CLI interface
│   ├── converter.py    # Docling integration
│   └── utils.py        # File handling utilities
└── tests/
    ├── fixtures/       # Sample Excel files
    ├── test_cli.py
    ├── test_converter.py
    └── test_integration.py
```