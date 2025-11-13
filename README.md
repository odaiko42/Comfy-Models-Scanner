# Comfy Models Scanner# Comfy Models Scanner



**Automated identification and classification tool for ComfyUI / Stable Diffusion model files****Automated identification and classification tool for ComfyUI / Stable Diffusion model files**



------



## 📋 Project Information## 📋 Project Information



- **Author**: Emmanuel Forgues- **Author**: Emmanuel Forgues

- **Email**: [ComfyModelsScanner@forgues.eu](mailto:ComfyModelsScanner@forgues.eu)- **Email**: [ComfyModelsScanner@forgues.eu](mailto:ComfyModelsScanner@forgues.eu)

- **Version**: 0.4.0- **Version**: 0.4.0

- **Current Phase**: Phase 5.1 - UI Foundation- **Current Phase**: Phase 5.1 - UI Foundation

- **Last Updated**: November 13, 2025- **Last Updated**: November 13, 2025

- **License**: MIT- **License**: MIT

- **Status**: Active Development- **Status**: Active Development



------



## 📖 Table of Contents## 📖 Table of Contents



1. [Overview](#overview)1. [Overview](#overview)

2. [Key Features](#key-features)2. [Key Features](#key-features)

3. [Architecture](#architecture)3. [Architecture](#architecture)

4. [Mechanisms and Components](#mechanisms-and-components)4. [Installation](#installation)

5. [Installation](#installation)5. [Usage Guide](#usage-guide)

6. [Usage Guide](#usage-guide)6. [Configuration](#configuration)

7. [Configuration](#configuration)7. [Development](#development)

8. [Database Schema](#database-schema)8. [Troubleshooting](#troubleshooting)

9. [Development](#development)9. [Roadmap](#roadmap)

10. [Troubleshooting](#troubleshooting)10. [Contributing](#contributing)

11. [Roadmap](#roadmap)

---

---

## 🎯 Overview

## 🎯 Overview

Comfy Models Scanner is a comprehensive desktop application designed for AI artists and developers who work with large collections of Stable Diffusion, SDXL, Flux, and other AI model files. The application automatically scans directories, identifies file formats, extracts metadata, and classifies models by type and base architecture.

Comfy Models Scanner is a comprehensive desktop application designed for AI artists and developers who work with large collections of Stable Diffusion, SDXL, Flux, and other AI model files. The application automatically scans directories, identifies file formats, extracts metadata, and classifies models by type and base architecture.

### Why Comfy Models Scanner?

### Why Comfy Models Scanner?

If you work with ComfyUI or Stable Diffusion and have hundreds of model files scattered across directories, you know the pain:

If you work with ComfyUI or Stable Diffusion and have hundreds of model files scattered across directories, you know the pain:- **Organization chaos**: Which files are LoRAs? Which are checkpoints?

- **Organization chaos**: Which files are LoRAs? Which are checkpoints?- **Duplicate detection**: Do I already have this model?

- **Duplicate detection**: Do I already have this model?- **Base model confusion**: Is this for SD1.5 or SDXL?

- **Base model confusion**: Is this for SD1.5 or SDXL?- **Metadata extraction**: What's inside this .safetensors file?

- **Metadata extraction**: What's inside this .safetensors file?- **Format variety**: PyTorch, SafeTensors, Diffusers pipelines...

- **Format variety**: PyTorch, SafeTensors, Diffusers pipelines...

Comfy Models Scanner solves these problems with automated scanning, intelligent classification, and a user-friendly interface.

Comfy Models Scanner solves these problems with automated scanning, intelligent classification, and a user-friendly interface.

---

### Current Status

## Current Status

**Phase 5.1 - UI Foundation** (In Progress)

## Current Status

#### Completed Phases ✅

- ✅ Phase 0.1: Infrastructure (Database, config, logging)**Phase 5.1 - UI Foundation** ✅ (In Progress)

- ✅ Phase 1.1: File Discovery (800+ files/second)

- ✅ Phase 1.2: Fingerprinting (SHA-256 streaming)### Completed Phases

- ✅ Phase 2.1: Format Detection (92.6% coverage)- ✅ Phase 0.1: Infrastructure (Database, config, logging)

- ✅ Phase 2.2: Metadata Parsing (SafeTensors, PyTorch, Diffusers)- ✅ Phase 1.1: File Discovery (800+ files/second)

- ✅ Phase 3.1: Classification Engine (19 built-in rules)- ✅ Phase 1.2: Fingerprinting (SHA-256 streaming)

- ✅ Phase 3.2: Base Model Detection (10+ architectures)- ✅ Phase 2.1: Format Detection (92.6% coverage)

- ✅ Phase 3.3: PyTorch Format Support- ✅ Phase 2.2: Metadata Parsing (SafeTensors, PyTorch, Diffusers)

- ✅ Phase 3.1: Classification Engine (19 built-in rules)

#### Test Results- ✅ Phase 3.2: Base Model Detection (10+ architectures)

- **Total test models**: 430 files- ✅ Phase 3.3: PyTorch Format Support

- **SafeTensors detected**: 145 files (33.7%)- 🚧 Phase 5.1: UI Foundation (Current)

- **PyTorch detected**: 285 files (66.3%)

- **Detection coverage**: 92.6% (398/430)### Test Results

- **Classification accuracy**: 85%+- **Total test models**: 430 files

- **SafeTensors detected**: 145 files (33.7%)

---- **PyTorch detected**: 285 files (66.3%)

- **Detection coverage**: 92.6% (398/430)

## ✨ Key Features- **Classification accuracy**: 85%+

- **Base model detection**: 78%+

### 🔍 Intelligent File Discovery

- **Multi-format support**: SafeTensors, PyTorch (.pt, .pth, .ckpt, .bin), ONNX, Diffusers pipelines---

- **Recursive scanning**: Generator-based architecture (800+ files/second)

- **Diffusers detection**: Automatic Hugging Face pipeline identification## ✨ Key Features

- **Hidden file filtering**: Skips system and hidden files

### 🔍 Intelligent File Discovery

### 🏷️ Automatic Classification- Multi-format support: SafeTensors, PyTorch (.pt, .pth, .ckpt, .bin), ONNX, Diffusers pipelines

- Recursive scanning with generator-based architecture (800+ files/second)

**9 Model Categories**:- Automatic Diffusers pipeline detection

- Checkpoint (full models)- Hidden file filtering

- LoRA (Low-Rank Adaptation)

- Embedding (textual inversions)### 🏷️ Automatic Classification

- ControlNet**9 Model Categories**:

- VAE (Variational Auto-Encoders)- Checkpoint (full models)

- CLIP (text encoders)- LoRA (Low-Rank Adaptation)

- TextEncoder- Embedding (textual inversions)

- Diffusers (Hugging Face pipelines)- ControlNet

- Upscaler- VAE (Variational Auto-Encoders)

- CLIP (text encoders)

**Features**:- TextEncoder

- Rule-based engine with 19+ built-in rules- Diffusers (Hugging Face pipelines)

- Confidence scoring (0.0-1.0)- Upscaler

- Evidence-based classification

- Conflict detection for ambiguous cases**Features**:

- Rule-based engine with 19+ built-in rules

### 🧬 Base Model Detection- Confidence scoring (0.0-1.0)

- Evidence-based classification

Automatically identifies underlying architecture:- Conflict detection for ambiguous cases

- SD1.5 (Stable Diffusion 1.5)- Priority-based rule evaluation

- SD2.1 (Stable Diffusion 2.1)

- SDXL Base & Refiner### 🧬 Base Model Detection

- Flux.1 (Schnell/Dev)Automatically identifies underlying architecture:

- Pony Diffusion- SD1.5 (Stable Diffusion 1.5)

- PixArt, SD3 Medium, SDXL Turbo- SD2.1 (Stable Diffusion 2.1)

- SDXL Base & Refiner

### 📊 Metadata Extraction- Flux.1 (Schnell/Dev)

- Pony Diffusion

#### SafeTensors Files- PixArt, SD3 Medium

- Tensor analysis (names, shapes, dtypes)- SDXL Turbo

- Parameter counting- And more...

- Architecture fingerprinting

- Header metadata parsing---



#### PyTorch Files## Installation

- State dict inspection

- Module detection### Requirements

- Network structure analysis- Python 3.10 or higher

- Pickle/ZIP format handling- Windows 10/11 (for final portable version)



#### Diffusers Pipelines### Setup

- Component detection (UNet, VAE, Scheduler)

- Model index parsing1. Clone or download this repository

- Pipeline class identification2. Install dependencies:



### 🔐 Fingerprinting```powershell

- SHA-256 hashing (streaming algorithm)pip install -r requirements.txt

- Duplicate detection```

- Fast processing (8 MB chunks)

- Safe file handling with timeouts3. Run the application:



### 💾 Database Management```powershell

- SQLite backend with WAL modepython app/main.py

- Automatic migrations```

- Indexed queries for performance

- Statistics views---



### 🖥️ User Interface## Usage (Phase 0.1)

- Qt-based GUI (PySide6)

- Three-panel layout (config, list, details)The current phase provides infrastructure testing commands:

- Real-time filtering

- Export capabilities (CSV, JSON)```powershell

- Statistics visualization# Display system status

python app/main.py

---

# Show database statistics

## 🏗️ Architecturepython app/main.py --db-stats



### High-Level Architecture# Test settings read/write

python app/main.py --test-settings

```

Comfy Models Scanner# Optimize database

│python app/main.py --vacuum

├── Presentation Layer (UI)

│   ├── Main Window (Qt/PySide6)# Use custom settings file

│   ├── Models View (TableView)python app/main.py --settings path/to/settings.yaml

│   ├── Detail Panels (TabWidget)```

│   └── Statistics Widgets

│---

├── Application Layer (Services)

│   ├── Scan Orchestration## Project Structure

│   ├── Export Services

│   └── UI Data Binding```

│comfy-models-scanner/

├── Domain Layer (Core Logic)├── app/

│   ├── Scanning Engine│   ├── main.py                    # Entry point

│   │   ├── File Discovery│   ├── bootstrap.py               # Initialization

│   │   ├── Format Detection│   ├── config/

│   │   ├── Fingerprinting│   │   ├── defaults.yaml          # Default settings

│   │   └── Metadata Parsing│   │   ├── schema_version.txt     # DB schema version

│   ├── Classification Engine│   │   └── migrations/

│   │   ├── Rule System│   │       └── 001_init.sql       # Initial DB schema

│   │   ├── Evidence Collection│   ├── core/

│   │   └── Confidence Scoring│   │   ├── utils/

│   └── Base Model Detection│   │   │   ├── log_utils.py       # Logging utilities

││   │   │   └── settings.py        # Settings management

├── Repository Layer (Data Access)│   │   ├── repository/

│   ├── Database Manager│   │   │   └── db.py              # Database manager

│   ├── DAO Objects│   │   ├── scanning/              # (Phase 1+)

│   └── Migration System│   │   ├── services/              # (Phase 4+)

││   │   └── workers/               # (Phase 4+)

└── Infrastructure Layer│   ├── ui/                        # (Phase 5+)

    ├── Configuration (YAML)│   └── tests/

    ├── Logging System├── docs/                          # Specifications

    └── Utilities├── build/                         # Build artifacts

```├── dist/                          # Distribution packages

├── requirements.txt

### Technology Stack└── README.md

```

- **Language**: Python 3.10+

- **GUI Framework**: PySide6 (Qt 6)---

- **Database**: SQLite 3 with WAL mode

- **Configuration**: YAML## Configuration

- **File Formats**: SafeTensors, PyTorch, JSON

- **Hashing**: SHA-256Settings are managed via YAML files:



### Project Structure- **Default settings**: `app/config/defaults.yaml`

- **User settings**: Specified via `--settings` flag

```

ComfyModelsScanner/### Key Settings

├── app/

│   ├── bootstrap.py           # Application initialization```yaml

│   ├── main.py                # CLI entry pointscanning:

│   ├── config/  max_depth: 10                    # Max directory recursion

│   │   ├── defaults.yaml      # Default configuration  extensions: [.safetensors, ...]  # File types to scan

│   │   └── migrations/        # SQL migration files

│   ├── core/performance:

│   │   ├── classification/    # Classification engine  workers: 4                       # Number of worker threads

│   │   ├── parsing/           # Metadata parsers  cache_enabled: true              # Enable hash caching

│   │   ├── repository/        # Data access layer

│   │   ├── scanning/          # Scanning enginelogging:

│   │   └── utils/             # Utilities  level: INFO                      # Log level

│   ├── ui/  rotation:

│   │   ├── main_window.py     # Main window    max_bytes: 10485760            # 10 MB per log file

│   │   ├── models.py          # Qt data models```

│   │   └── statistics_widget.py

│   └── tests/---

├── data/

│   ├── cache/## Database

│   ├── exports/

│   └── logs/SQLite database with automatic schema migrations.

├── docs/

├── main_window_app.py         # GUI entry point**Tables (Phase 0.1):**

├── requirements.txt- `runs` - Scan execution tracking

└── README.md- `artifacts` - Discovered files/models

```- `evidence` - Classification evidence

- `overrides` - User-defined rules

---- `hash_cache` - Performance cache

- `schema_migrations` - Migration tracking

## 🔧 Mechanisms and Components

**Location:** `data/app.db` (created automatically)

### 1. File Discovery Engine

---

**Purpose**: Recursively scan directories to find model files.

## Development

**How it works**:

- Generator-based traversal for memory efficiency### Running Tests (future)

- Extension filtering (.safetensors, .pt, .pth, .ckpt, .bin, .onnx)

- Diffusers directory detection (model_index.json)```powershell

- Hidden file exclusionpytest app/tests/

- ~800 files/second performance```



**Key Components**:### Code Formatting

- `DiscoveryEngine` in `app/core/scanning/discover.py`

- `PathUtils` for path normalization```powershell

- `DiscoveredItem` dataclass for resultsblack app/

```

### 2. Format Detection

### Type Checking

**Purpose**: Identify file format without full parsing.

```powershell

**Methods**:mypy app/

- Magic bytes inspection```

- SafeTensors: length-prefixed header check

- PyTorch: pickle protocol or ZIP signature---

- Diffusers: model_index.json detection

- ONNX: protobuf magic bytes## Roadmap



**Key Components**:- **Phase 0**: ✅ Infrastructure (current)

- `FormatDetector` in `app/core/scanning/format_detector.py`- **Phase 1**: File discovery and hashing

- `SafeFileReader` for protected access- **Phase 2**: Metadata extraction (safetensors, diffusers, pt/ckpt)

- `FormatInfo` dataclass- **Phase 3**: Classification engine with scoring

- **Phase 4**: Services, caching, exports

### 3. Fingerprinting (SHA-256)- **Phase 5**: PySide6 GUI

- **Phase 6**: Portable Windows packaging

**Purpose**: Generate unique hash for deduplication.

---

**Features**:

- Streaming algorithm (8 MB chunks)## License

- Memory efficient (no full file loading)

- Timeout protectionTo be determined

- Handles multi-GB files

---

**Key Components**:

- `FingerprintEngine` in `app/core/scanning/fingerprint.py`## Documentation

- `SafeFileReader` with chunk iteration

See `docs/` directory for detailed specifications:

### 4. Metadata Parsing- `Identification et de Classification.md` - Functional specification

- `Spécification d'Architecture.md` - Technical architecture

**SafeTensors Parser**:- `plan d'implémentation priorisé.md` - Implementation roadmap

- Header reading and JSON parsing

- Tensor enumeration (names, shapes, dtypes)---

- Parameter counting

- Architecture detection## Acceptance Criteria (Full Project)



**PyTorch Parser**:- Type classification: F1-score ≥ 0.90

- Format detection (pickle vs ZIP)- Base model detection: Accuracy ≥ 0.85

- State dict extraction- Scan performance: 1,000 files < 5 minutes

- Module analysis- Cache efficiency: Re-scan speed-up ≥ 80%

- Config parsing- Security: No arbitrary code execution

- Portability: Single ZIP, no installation required

**Diffusers Parser**:

- Component discovery---

- Config reading

- Pipeline identification**Phase 0.1 - November 2025**

- Model index parsing

**Key Components**:
- `SafeTensorsParser` in `app/core/parsing/safetensors_parser.py`
- `PyTorchParser` in `app/core/scanning/pytorch_parser.py`
- `DiffusersParser` in `app/core/parsing/diffusers_parser.py`

### 5. Classification Engine

**Purpose**: Automatically categorize models.

**Process**:
1. Rule loading (built-in and custom)
2. Evidence collection from metadata
3. Rule evaluation by priority
4. Confidence calculation
5. Category assignment
6. Conflict detection

**Rule Structure**:
- Name and category
- Priority (higher = evaluated first)
- Base confidence (0.0-1.0)
- Conditions (has_evidence, evidence_contains, etc.)
- Logical operators (all_of, any_of, not_condition)

**Built-in Rules** (19 total):
- Diffusers (priority 90-95, confidence 0.95-0.98)
- LoRA (priority 80-85, confidence 0.90-0.95)
- ControlNet (priority 75-80, confidence 0.85-0.92)
- VAE (priority 65-75, confidence 0.70-0.90)
- CLIP/TextEncoder (priority 65-70, confidence 0.82-0.88)
- Embedding (priority 60-65, confidence 0.80-0.85)
- Checkpoint (priority 45-60, confidence 0.70-0.92)
- Upscaler (priority 40-45, confidence 0.88)

**Key Components**:
- `ClassificationEngine` in `app/core/classification/engine.py`
- `Rule` class in `app/core/classification/rules.py`
- `BUILTIN_RULES` in `app/core/classification/builtin_rules.py`

### 6. Base Model Detection

**Purpose**: Identify underlying architecture.

**Process**:
- Evidence collection (CLIP dims, UNet channels, etc.)
- Pattern matching against known architectures
- Multi-model support
- Confidence scoring

**Detected Architectures**:
- SD1.5, SD2.1, SDXL Base, SDXL Refiner
- Flux.1 Schnell/Dev
- Pony Diffusion
- PixArt, SD3 Medium, SDXL Turbo

**Key Components**:
- `BaseModelDetector` in `app/core/classification/base_model_detector.py`
- `BASE_MODEL_RULES` in `app/core/classification/base_model_rules.py`

### 7. Database Management

**Schema**:
- **artifacts**: Core model information
- **artifact_files**: Diffusers pipeline files
- **metadata_json**: Raw metadata storage
- **runs**: Scan session tracking
- **classification_evidence**: Evidence trail
- **statistics views**: Pre-computed aggregations

**Features**:
- SQLite with WAL mode
- Automatic migrations
- Indexed queries
- Foreign key constraints

**Key Components**:
- `DatabaseManager` in `app/core/repository/db.py`
- Migration files in `app/config/migrations/`
- DAO objects in `app/core/repository/dao_models.py`

### 8. Configuration System

**Features**:
- YAML-based configuration
- User overrides (user_settings.yaml)
- Default values (defaults.yaml)
- Schema versioning

**Key Settings**:
- Scanning: chunk_size_mb, max_file_size_gb, timeout
- Database: path, wal_mode
- Logging: level, max_size_mb, backup_count

**Key Components**:
- `Settings` in `app/core/utils/settings.py`

### 9. Logging System

**Features**:
- Rotating file logs (10 MB max)
- Structured logging
- Multiple log levels
- Performance metrics

**Location**: `data/logs/scanner.log`

**Key Components**:
- `log_utils.py` in `app/core/utils/`

---

## 💿 Installation

### System Requirements

- **OS**: Windows 10/11, Linux, macOS
- **Python**: 3.10 or higher
- **Disk Space**: 500 MB
- **RAM**: 4 GB minimum, 8 GB recommended
- **Storage**: SSD recommended

### From Source

#### Step 1: Clone Repository

```powershell
git clone https://github.com/yourusername/ComfyModelsScanner.git
cd ComfyModelsScanner
```

#### Step 2: Create Virtual Environment

```powershell
# Create venv
python -m venv venv

# Activate (Windows)
.\venv\Scripts\Activate.ps1

# Activate (Linux/macOS)
source venv/bin/activate
```

#### Step 3: Install Dependencies

```powershell
# Upgrade pip
python -m pip install --upgrade pip

# Install packages
pip install -r requirements.txt
```

**Core Dependencies**:
- PySide6 - Qt GUI framework
- PyYAML - Configuration parsing
- safetensors - SafeTensors support
- torch (optional) - PyTorch parsing

#### Step 4: Initialize Application

```powershell
python -m app.bootstrap
```

Creates:
- `data/` directory structure
- SQLite database with schema
- Default configuration
- Logging system

#### Step 5: Verify Installation

```powershell
# Test CLI
python app/main.py --help

# Run GUI
python main_window_app.py
```

---

## 📘 Usage Guide

### Graphical Interface (GUI)

#### Starting the Application

```powershell
# Activate venv
.\venv\Scripts\Activate.ps1

# Launch GUI
python main_window_app.py
```

Or use batch file:
```powershell
.\run_app.bat
```

#### Main Window Layout

**Left Panel: Configuration & Filters**
- Scan Configuration:
  - Directory selector
  - File type checkboxes
  - Scan button
- Filter Panel:
  - Format filter
  - Category filter
  - Base model filter
  - Search box

**Center Panel: Model List**
- Sortable table:
  - Name, Format, Category
  - Size, Base Model, Confidence
- Click headers to sort
- Select row to view details

**Right Panel: Detail View**
- Overview Tab: Basic info
- Metadata Tab: Format-specific data
- Evidence Tab: Classification evidence
- Files Tab: Diffusers components

#### Scanning Models

1. **Select Directory**: Click Browse, choose models folder
2. **Choose File Types**: Check SafeTensors, PyTorch, Diffusers
3. **Start Scan**: Click "Start Scan" button
4. **View Results**: List populates automatically

#### Filtering Results

- **By Format**: Dropdown (All, SafeTensors, PyTorch, etc.)
- **By Category**: Dropdown (All, LoRA, Checkpoint, etc.)
- **By Base Model**: Dropdown (All, SD1.5, SDXL, etc.)
- **By Search**: Type in search box (name/path)
- **Reset**: Click "Clear" button

#### Exporting Results

1. **CSV Export**: File → Export → Export to CSV
2. **JSON Export**: File → Export → Export to JSON
3. **Selected Only**: Select models, File → Export → Export Selected

#### Statistics View

- View → Statistics (Ctrl+T)
- Shows:
  - Total models scanned
  - Format distribution
  - Category breakdown
  - Base model distribution
  - Detection coverage

### Command Line Interface (CLI)

#### Basic Scan

```powershell
python app/main.py --scan "C:\path\to\models"
```

#### Scan with Options

```powershell
# Specific formats
python app/main.py --scan "C:\models" --formats safetensors,pytorch

# Export to CSV
python app/main.py --scan "C:\models" --export "results.csv"

# Verbose output
python app/main.py --scan "C:\models" --verbose

# Debug mode
python app/main.py --scan "C:\models" --debug
```

#### View Statistics

```powershell
python app/main.py --stats
```

#### List Models

```powershell
# All models
python app/main.py --list

# Filter by category
python app/main.py --list --category lora

# Filter by base model
python app/main.py --list --base-model sdxl
```

#### Database Operations

```powershell
# Verify integrity
python app/main.py --verify

# Optimize
python app/main.py --optimize

# Clear database
python app/main.py --clear --force
```

---

## ⚙️ Configuration

Edit `user_settings.yaml` to customize:

```yaml
# Scanning settings
scanning:
  chunk_size_mb: 16
  parallel_workers: 4
  max_file_size_gb: 50
  timeout_seconds: 300

# Classification settings
classification:
  min_confidence: 0.7

# UI settings
ui:
  theme: "dark"
  font_size: 12

# Export settings
exports:
  default_format: "csv"
  include_metadata: true

# Database settings
database:
  path: "data/models.db"
  wal_mode: true

# Logging settings
logging:
  level: "INFO"
  max_size_mb: 10
  backup_count: 5
```

---

## 💾 Database Schema

### Main Tables

#### artifacts
Core model information.

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| path | TEXT | File/directory path |
| sha256_hash | TEXT | SHA-256 fingerprint |
| format | TEXT | SafeTensors/PyTorch/Diffusers |
| size_bytes | INTEGER | File size |
| category | TEXT | Model category |
| category_confidence | REAL | Confidence (0.0-1.0) |
| base_model | TEXT | Base architecture |
| base_model_confidence | REAL | Detection confidence |
| first_seen_at | INTEGER | First scan timestamp |
| last_seen_at | INTEGER | Last scan timestamp |

#### artifact_files
Diffusers pipeline files.

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| artifact_id | INTEGER | FK to artifacts |
| relative_path | TEXT | Path in pipeline |
| component_type | TEXT | Component name |
| size_bytes | INTEGER | File size |

#### metadata_json
Raw metadata storage.

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| artifact_id | INTEGER | FK to artifacts |
| metadata_type | TEXT | Type (header/config) |
| json_data | TEXT | JSON metadata |

#### runs
Scan session tracking.

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| started_at | INTEGER | Start timestamp |
| completed_at | INTEGER | Completion timestamp |
| total_files | INTEGER | Files processed |
| status | TEXT | running/completed/failed |

---

## 🛠️ Development

### Running Tests

```powershell
# All tests
pytest

# Specific file
pytest app/tests/unit/test_discovery.py

# With coverage
pytest --cov=app --cov-report=html

# View coverage
start htmlcov/index.html
```

### Code Style

- **Formatter**: Black (line length 100)
- **Linter**: Flake8
- **Type hints**: mypy

```powershell
# Format
black app/

# Lint
flake8 app/

# Type check
mypy app/
```

### Building Executable

```powershell
# Install PyInstaller
pip install pyinstaller

# Build
python build_exe.py

# Output: dist/ComfyModelsScanner/
```

---

## ❓ Troubleshooting

### Common Issues

#### "Cannot open database file"
**Solution**:
```powershell
python app/main.py --verify
```

#### "Scan takes very long"
**Solution**:
- Increase chunk size in settings
- Use SSD storage
- Exclude network drives

#### "PyTorch files not detected"
**Solution**:
```powershell
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

#### "GUI doesn't start"
**Solution**:
```powershell
pip uninstall PySide6
pip install PySide6
```

### Log Files

Location: `data/logs/scanner.log`

Enable debug logging:
```powershell
python main_window_app.py --debug
```

### Getting Help

- 📧 Email: [ComfyModelsScanner@forgues.eu](mailto:ComfyModelsScanner@forgues.eu)
- 🐛 Issues: GitHub Issues page
- 📖 Docs: `docs/` directory

---

## 🗺️ Roadmap

### Completed ✅
- ✅ Infrastructure
- ✅ File Discovery
- ✅ Fingerprinting
- ✅ Format Detection
- ✅ Metadata Parsing
- ✅ Classification Engine
- ✅ Base Model Detection
- ✅ PyTorch Support
- 🚧 UI Foundation (In Progress)

### Upcoming 🚀

#### Phase 5.2: UI Enhancements
- Model preview thumbnails
- Batch operations
- Tag system
- Custom collections
- Theme switching

#### Phase 6: Packaging
- Portable Windows executable
- Linux AppImage
- macOS .app bundle
- Auto-update system

#### Future Features 💡
- Plugin system
- Cloud sync
- ComfyUI integration
- Model merging detection
- Training metadata extraction

---

## 🤝 Contributing

Contributions welcome!

### Reporting Bugs
1. Check existing issues
2. Create new issue with:
   - Clear description
   - Steps to reproduce
   - System info
   - Log files

### Contributing Code
1. Fork repository
2. Create feature branch
3. Make changes
4. Add tests
5. Run test suite
6. Submit Pull Request

---

## 📄 License

MIT License - see LICENSE file for details.

### Third-Party Licenses
- PySide6 (LGPL)
- PyYAML (MIT)
- safetensors (Apache 2.0)

See `app/resources/third_party_notices/` for details.

---

## 🙏 Acknowledgments

- **ComfyUI Team**: Amazing AI workflow platform
- **Hugging Face**: SafeTensors format and Diffusers
- **Stable Diffusion Community**: Inspiration and standards
- **Qt Project**: Excellent GUI framework

---

## 📊 Project Statistics

- **Lines of Code**: ~15,000
- **Test Coverage**: 75%+
- **Supported Formats**: 5
- **Model Categories**: 9
- **Base Architectures**: 10+
- **Classification Rules**: 19+
- **Detection Coverage**: 92.6%

---

**Built with ❤️ by Emmanuel Forgues**

*Last Updated: November 13, 2025*
