# Tasks: Excel to Markdown Converter

**Input**: Design documents from `/specs/001-build-an-application/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Execution Flow (main)
```
1. Load plan.md from feature directory
   → Extract: Python 3.11, Click CLI, Docling backend, single project structure
2. Load optional design documents:
   → data-model.md: Extract entities → model tasks
   → contracts/cli_contract.md: CLI interface → contract test task
   → quickstart.md: Extract test scenarios → integration tests
3. Generate tasks by category:
   → Setup: project init, dependencies, linting
   → Tests: contract tests, integration tests
   → Core: models, services, CLI commands
   → Integration: file I/O, error handling, logging
   → Polish: unit tests, performance, docs
4. Apply task rules:
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
5. Number tasks sequentially (T001, T002...)
6. Generate dependency graph
7. Create parallel execution examples
8. Validate task completeness ✅
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Single project**: `src/`, `tests/` at repository root
- Paths shown below assume single project structure per plan.md

## Phase 3.1: Setup

- [ ] T001 Create project structure: `src/excel_to_md/`, `tests/fixtures/`, `tests/contract/`, `tests/integration/`, `tests/unit/`
- [ ] T002 Initialize Python project with `pyproject.toml` using uv: click>=8.0, docling>=2.0, pytest>=7.0
- [ ] T003 [P] Configure linting: `pyproject.toml` with ruff, mypy, and pytest configuration

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**

- [ ] T004 [P] CLI contract test for basic conversion in `tests/contract/test_cli_basic.py`
- [ ] T005 [P] CLI contract test for sheet selection in `tests/contract/test_cli_sheets.py` 
- [ ] T006 [P] CLI contract test for output options in `tests/contract/test_cli_output.py`
- [ ] T007 [P] CLI contract test for help and version in `tests/contract/test_cli_info.py`
- [ ] T008 [P] Integration test for single sheet conversion in `tests/integration/test_single_sheet.py`
- [ ] T009 [P] Integration test for multi-sheet conversion in `tests/integration/test_multi_sheet.py`
- [ ] T010 [P] Integration test for error handling in `tests/integration/test_error_handling.py`
- [ ] T011 [P] Integration test for Git diff compatibility in `tests/integration/test_git_diff.py`
- [ ] T012 [P] Create test fixtures: sample Excel files in `tests/fixtures/` (simple.xlsx, multi_sheet.xlsx, complex.xlsx)

## Phase 3.3: Core Implementation (ONLY after tests are failing)

- [ ] T013 [P] ExcelFile model in `src/excel_to_md/models/excel_file.py`
- [ ] T014 [P] Worksheet model in `src/excel_to_md/models/worksheet.py`
- [ ] T015 [P] MarkdownFile model in `src/excel_to_md/models/markdown_file.py`
- [ ] T016 [P] ConversionRequest model in `src/excel_to_md/models/conversion_request.py`
- [ ] T017 [P] ConversionResult model in `src/excel_to_md/models/conversion_result.py`
- [ ] T018 [P] Excel parser service using Docling in `src/excel_to_md/services/excel_parser.py`
- [ ] T019 [P] Markdown generator service in `src/excel_to_md/services/markdown_generator.py`
- [ ] T020 [P] File utilities for I/O operations in `src/excel_to_md/utils/file_utils.py`
- [ ] T021 Main converter service in `src/excel_to_md/services/converter.py` (coordinates parser and generator)
- [ ] T022 Click CLI interface in `src/excel_to_md/cli/main.py`
- [ ] T023 CLI command handlers in `src/excel_to_md/cli/commands.py`

## Phase 3.4: Integration

- [ ] T024 Error handling and custom exceptions in `src/excel_to_md/exceptions.py`
- [ ] T025 Configuration management in `src/excel_to_md/config.py`
- [ ] T026 Structured logging setup in `src/excel_to_md/logging_config.py`
- [ ] T027 Progress indicators and user feedback in `src/excel_to_md/utils/progress.py`
- [ ] T028 Package initialization and entry points in `src/excel_to_md/__init__.py`

## Phase 3.5: Polish

- [ ] T029 [P] Unit tests for ExcelFile validation in `tests/unit/test_excel_file.py`
- [ ] T030 [P] Unit tests for Worksheet model in `tests/unit/test_worksheet.py`
- [ ] T031 [P] Unit tests for file utilities in `tests/unit/test_file_utils.py`
- [ ] T032 [P] Unit tests for conversion logic in `tests/unit/test_converter.py`
- [ ] T033 Performance tests for large Excel files in `tests/performance/test_large_files.py`
- [ ] T034 [P] Update README.md with installation and usage instructions
- [ ] T035 [P] Create CHANGELOG.md for version tracking
- [ ] T036 Manual testing verification using quickstart.md scenarios

## Dependencies

**Tests before implementation (TDD)**:
- T004-T012 must complete and FAIL before T013-T023

**Model dependencies**:
- T013-T017 (models) before T018-T021 (services)
- T018-T020 (services) before T021 (main converter)
- T021 (converter) before T022-T023 (CLI)

**Integration dependencies**:
- T022-T023 (CLI) before T024-T028 (integration features)
- All implementation (T013-T028) before polish (T029-T036)

## Parallel Execution Examples

### Phase 3.2 - Test Creation (All Parallel)
```bash
# Launch T004-T011 together (different test files):
Task: "CLI contract test for basic conversion in tests/contract/test_cli_basic.py"
Task: "CLI contract test for sheet selection in tests/contract/test_cli_sheets.py"
Task: "CLI contract test for output options in tests/contract/test_cli_output.py"
Task: "CLI contract test for help and version in tests/contract/test_cli_info.py"
Task: "Integration test for single sheet conversion in tests/integration/test_single_sheet.py"
Task: "Integration test for multi-sheet conversion in tests/integration/test_multi_sheet.py"
Task: "Integration test for error handling in tests/integration/test_error_handling.py"
Task: "Integration test for Git diff compatibility in tests/integration/test_git_diff.py"
```

### Phase 3.3a - Model Creation (Parallel)
```bash
# Launch T013-T017 together (different model files):
Task: "ExcelFile model in src/excel_to_md/models/excel_file.py"
Task: "Worksheet model in src/excel_to_md/models/worksheet.py"
Task: "MarkdownFile model in src/excel_to_md/models/markdown_file.py"
Task: "ConversionRequest model in src/excel_to_md/models/conversion_request.py"
Task: "ConversionResult model in src/excel_to_md/models/conversion_result.py"
```

### Phase 3.3b - Service Creation (Parallel)
```bash
# Launch T018-T020 together (different service files):
Task: "Excel parser service using Docling in src/excel_to_md/services/excel_parser.py"
Task: "Markdown generator service in src/excel_to_md/services/markdown_generator.py"
Task: "File utilities for I/O operations in src/excel_to_md/utils/file_utils.py"
```

### Phase 3.5 - Unit Tests (Parallel)
```bash
# Launch T029-T032, T034-T035 together (different test files):
Task: "Unit tests for ExcelFile validation in tests/unit/test_excel_file.py"
Task: "Unit tests for Worksheet model in tests/unit/test_worksheet.py"
Task: "Unit tests for file utilities in tests/unit/test_file_utils.py"
Task: "Unit tests for conversion logic in tests/unit/test_converter.py"
Task: "Update README.md with installation and usage instructions"
Task: "Create CHANGELOG.md for version tracking"
```

## Task Details

### Test Requirements
- All CLI tests must use Click's testing utilities
- Integration tests must use real Excel files from `tests/fixtures/`
- Tests must assert on actual file creation and content
- Git diff tests must verify line-by-line change detection

### Implementation Requirements  
- Follow data model specifications exactly
- Use Docling as primary conversion backend
- Implement comprehensive error handling with structured logging
- Support both sheet name and index selection
- Generate GitHub-flavored Markdown tables by default

### File Structure Requirements
```
src/excel_to_md/
├── __init__.py
├── models/
│   ├── __init__.py
│   ├── excel_file.py
│   ├── worksheet.py
│   ├── markdown_file.py
│   ├── conversion_request.py
│   └── conversion_result.py
├── services/
│   ├── __init__.py
│   ├── excel_parser.py
│   ├── markdown_generator.py
│   └── converter.py
├── cli/
│   ├── __init__.py
│   ├── main.py
│   └── commands.py
├── utils/
│   ├── __init__.py
│   ├── file_utils.py
│   └── progress.py
├── config.py
├── exceptions.py
└── logging_config.py
```

## Validation Checklist ✅
*GATE: Checked by main() before returning*

- [x] All contracts have corresponding tests (T004-T007 cover CLI contract)
- [x] All entities have model tasks (T013-T017 cover all data model entities)
- [x] All tests come before implementation (T004-T012 before T013-T023)
- [x] Parallel tasks truly independent (different files, no shared dependencies)
- [x] Each task specifies exact file path
- [x] No task modifies same file as another [P] task

## Notes
- [P] tasks = different files, no dependencies
- Verify tests fail before implementing (TDD requirement)
- Commit after each task completion
- Use `uv` for all Python environment management
- Follow constitutional TDD principles strictly