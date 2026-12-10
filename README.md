# CCSDS Time Code Prototype

A Python implementation of CCSDS Time Code Formats as specified in **CCSDS 301.0-P-4.1**. This library provides support for multiple time code formats (CUC, CDS, CCS, ASCII, PB5J) with flexible time handling backends.

## Overview

This project implements the Consultative Committee for Space Data Systems (CCSDS) Time Code Formats, which are standardized formats for representing time in space missions. The implementation supports:

- **CUC (CCSDS Unsegmented Time Code)**: Binary time code with configurable basic and fractional time units
- **CDS (CCSDS Day Segmented Time Code)**: Time code segmented into days, milliseconds, and sub-milliseconds
- **CCS (CCSDS Calendar Segmented Time Code)**: Calendar-based time code with BCD encoding
- **ASCII**: Human-readable ASCII time code format
- **PB5J**: Truncated Julian Day Count System (NASA Parallel Grouped Binary Time Code)

## Features

- Multiple time code format implementations (CUC, CDS, CCS, ASCII, PB5J)
- Pluggable time handling backends:
  - `my`: Custom high-precision implementation using `gmpy2`
  - `astropy`: Astropy library for astronomical time calculations
  - `spice`: NASA SPICE toolkit via `spiceypy`
  - `skyfield`: Skyfield library for astronomical calculations
  - `spacepy`: SpacePy library for space physics applications
- P-field and T-field generation for binary time codes
- Time code packing and unpacking
- Support for custom epochs
- High-precision time calculations with leap second handling

## Installation

### Prerequisites

- Python 3.x
- Required dependencies (see `requirements.txt`)

### Install Dependencies

```bash
pip install -r requirements.txt
```

The required packages are:
- `gmpy2`: High-precision arithmetic
- `astropy`: Astronomical time calculations
- `spiceypy`: Python interface to NASA SPICE toolkit
- `spacepy`: Space physics data analysis
- `skyfield`: Astronomical calculations

## Usage

### Command Line Interface

The main script provides a command-line interface for generating time codes:

```bash
python main.py --code CUC --utc "2024-01-01T12:00:00.000000" --epoch "1958-01-01T00:00:00Z" --library my
```

#### Arguments

- `--code`: Time code format (`CUC`, `CDS`, `CCS`, `ASCII`, or `PB5J`). Default: `CUC`
- `--utc`: UTC time string in ISO 8601 format. Default: current UTC time
- `--epoch`: Epoch time string in ISO 8601 format. Default: `1958-01-01T00:00:00Z`
- `--library`: Time handling library (`my`, `astropy`, `spice`, `skyfield`, or `spacepy`). Default: `my`

#### Examples

**Generate CUC time code:**
```bash
python main.py --code CUC --utc "2024-01-01T12:00:00.000000"
```

**Generate CDS time code with custom epoch:**
```bash
python main.py --code CDS --utc "2024-01-01T12:00:00.000000" --epoch "2000-01-01T00:00:00Z"
```

**Generate CCS time code using Astropy:**
```bash
python main.py --code CCS --utc "2024-01-01T12:00:00.000000" --library astropy
```

### Programmatic Usage

#### CUC Time Code

```python
from ccsds_timecode.cuc import CCSDS_TimeCode_CUC

# Create a CUC time code instance
time_code = CCSDS_TimeCode_CUC(
    epoch="1958-01-01T00:00:00Z",
    basic_time_unit=1,
    num_basic_octets=4,
    num_fractional_octets=2,
    library="my"
)

# Get P-field and T-field
utc = "2024-01-01T12:00:00.000000"
p_field = time_code.get_p_field()
t_field = time_code.get_t_field(utc)

# Unpack a time code
time_code_bytes = p_field + t_field
p_field_dict, utc_string = time_code.unpack_time_code(time_code_bytes)
```

#### CDS Time Code

```python
from ccsds_timecode.cds import CCSDS_TimeCode_CDS

time_code = CCSDS_TimeCode_CDS(
    epoch="1958-01-01T00:00:00Z",
    epoch_id=0b0,
    length_of_day_segment=0b0,
    length_of_subms_segment=0b01,
    library="my"
)

utc = "2024-01-01T12:00:00.000000"
p_field = time_code.get_p_field()
t_field = time_code.get_t_field(utc)
```

#### CCS Time Code

```python
from ccsds_timecode.ccs import CCSDS_TimeCode_CCS

time_code = CCSDS_TimeCode_CCS(
    calendar_variation_flag=0b0,
    resolution=0b110,
    library="my"
)

utc = "2024-01-01T12:00:00.000000"
p_field = time_code.get_p_field()
t_field = time_code.get_t_field(utc)
```

#### ASCII Time Code

```python
from ccsds_timecode.ascii import CCSDS_TimeCode_ASCII

time_code = CCSDS_TimeCode_ASCII(code_type="A")
utc = "2024-01-01T12:00:00.000000"
t_field = time_code.get_t_field(utc)  # Returns ASCII-encoded bytes
```

#### PB5J Time Code

```python
from ccsds_timecode.pb5j import TimeCode_PB5J

time_code = TimeCode_PB5J(library="my")
utc = "2024-01-01T12:00:00.000000"
t_field = time_code.get_t_field(utc)
```

## Project Structure

```
ccsds_timecode_prototype1/
├── ccsds_timecode/          # Time code format implementations
│   ├── timecode_base.py     # Abstract base class for time codes
│   ├── cuc.py               # CUC implementation
│   ├── cds.py               # CDS implementation
│   ├── ccs.py               # CCS implementation
│   ├── ascii.py             # ASCII implementation
│   ├── pb5j.py              # PB5J implementation
│   └── utils.py             # Utility functions
├── handlers/                # Time handling backends
│   ├── time_handler_base.py # Abstract base class for handlers
│   ├── my_time_handler.py   # Custom gmpy2-based handler
│   ├── astropy_time_handler.py
│   ├── spice_time_handler.py
│   ├── skyfield_time_handler.py
│   └── spacepy_time_handler.py
├── tests/                   # Test files
├── main.py                  # Command-line interface
├── time_handler.py          # Factory for creating time handlers
├── time_exceptions.py       # Custom exceptions
└── requirements.txt         # Python dependencies
```

## Architecture

### Time Code Classes

All time code implementations inherit from `CCSDS_TimeCode`, which provides:
- `get_p_field()`: Returns the P-field (parameter field) as bytes
- `get_t_field(utc)`: Returns the T-field (time field) as bytes for a given UTC time
- `unpack_time_code(time_code)`: Unpacks a time code byte sequence into fields and UTC string
- `get_total_seconds(utc)`: Calculates total seconds between epoch and UTC time
- `utc_string(elapsed_seconds)`: Converts elapsed seconds to UTC string

### Time Handlers

Time handlers implement the `TimeHandlerBase` interface and provide:
- `total_seconds(utc)`: Calculate seconds between epoch and UTC time
- `utc_string(elapsed_seconds)`: Convert elapsed seconds to UTC string
- `cal_to_jd(year, month, day)`: Convert calendar date to Julian Day

The `TimeHandler` factory class creates appropriate handler instances based on the specified library.

### Custom Time Handler (my)

The `my` time handler uses `gmpy2` for high-precision calculations and includes:
- TAI-UTC offset calculations with historical leap second data
- Support for epochs from 1961 onwards
- High-precision floating-point arithmetic

## Testing

Test files are located in the `tests/` directory:

- `test_timecode_cuc.py`
- `test_timecode_cds.py`
- `test_timecode_ccs.py`
- `test_timecode_cuc.py`
- `test_timecode_pb5j.py`
- `test_tai.py`

Run tests using your preferred test runner (e.g., `pytest`).

## References

- **CCSDS 301.0-P-4.1**: TIME CODE FORMATS
- **NASA Technical Memorandum 80606**: A Grouped Binary Time Code for Telemetry and Space Applications (A. R. Chi, December 1979) - Reference for PB5J format

## Notes

- The CUC format supports both Level 1 (1958-01-01 epoch) and Level 2 (agency-defined epoch) time codes
- The CDS format supports different segment lengths for day and sub-millisecond segments
- The CCS format supports both calendar date and day-of-year variations
- Leap second handling is implemented in the time handlers, particularly in the `my` handler
- The PB5J format uses Truncated Julian Day (TJD) with an epoch of 1968-05-24

## License

[Specify license if applicable]

## Contributing

[Contributing guidelines if applicable]
