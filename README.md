# WASM-SDK-CORE-PY

Python bindings for WASM SDK Core using **pyo3** (Rust-Python bindings) and **Boa** (JavaScript engine), packaged for the Python community. This library enables seamless integration of WebAssembly modules with Python execution.

## Features

- **pyo3 Integration**: High-performance Rust-Python bindings
- **Boa Engine**: Embeddable JavaScript engine written in Rust
- **Dual Language Support**: Execute both Python and JavaScript code
- **WebAssembly Support**: Native WASM module execution
- **Type Hints**: Full type annotation support for better IDE integration
- **Python 3.11+**: Built for modern Python versions
- **Comprehensive Testing**: pytest test suite with high coverage

## Installation

### From PyPI (when published)

```bash
pip install wasm-sdk-core-py
```

### From Source

```bash
# Clone the repository
git clone https://github.com/wasm-sdk/wasm-sdk-core-py
cd wasm-sdk-core-py

# Install maturin (build tool for pyo3 projects)
pip install maturin

# Build and install in development mode
maturin develop

# Or build wheel
maturin build --release
pip install target/wheels/*.whl
```

## Quick Start

```python
from wasm_sdk_core import init, Runtime, RuntimeConfig

# Initialize with default configuration
runtime = init()

# Execute Python code
result = runtime.execute_python("2 + 2")
print(result)  # 4

# Execute JavaScript code through Boa
js_result = runtime.execute_javascript("console.log('Hello!')")

# Create with custom configuration
config = RuntimeConfig(
    pyo3_enabled=True,
    boa_enabled=True,
    max_memory=512 * 1024 * 1024,  # 512MB
    wasm_support=True
)
custom_runtime = Runtime(config)
```

## API Reference

### Functions

#### `init() -> Runtime`

Initialize a runtime with default configuration.

**Returns**: `Runtime` instance

```python
runtime = init()
```

#### `version() -> str`

Get the library version.

**Returns**: Version string

```python
ver = version()  # "0.1.0"
```

### Classes

#### `RuntimeConfig`

Configuration class for the runtime.

**Parameters**:
- `pyo3_enabled` (bool): Enable pyo3 Python integration (default: `True`)
- `boa_enabled` (bool): Enable Boa JavaScript engine (default: `True`)
- `max_memory` (int): Maximum memory in bytes (default: 1GB)
- `wasm_support` (bool): Enable WebAssembly support (default: `True`)

**Example**:
```python
config = RuntimeConfig(
    max_memory=256 * 1024 * 1024,
    wasm_support=True
)
```

#### `Runtime`

Main runtime class for executing Python and JavaScript code.

##### Constructor

```python
Runtime(config: Optional[RuntimeConfig] = None)
```

**Parameters**:
- `config` (optional): RuntimeConfig instance

**Example**:
```python
runtime = Runtime()
# or
runtime = Runtime(RuntimeConfig(max_memory=512 * 1024 * 1024))
```

##### Methods

###### `is_pyo3_enabled() -> bool`

Check if pyo3 is enabled.

```python
if runtime.is_pyo3_enabled():
    print("pyo3 is ready!")
```

###### `is_boa_enabled() -> bool`

Check if Boa engine is enabled.

```python
if runtime.is_boa_enabled():
    print("Boa is ready!")
```

###### `is_initialized() -> bool`

Check if runtime is initialized.

```python
assert runtime.is_initialized()
```

###### `execute_python(code: str) -> Any`

Execute Python code.

**Parameters**:
- `code`: Python code string

**Returns**: Execution result

**Raises**: `RuntimeError` if runtime not initialized or pyo3 disabled

```python
result = runtime.execute_python("[1, 2, 3, 4, 5]")
```

###### `execute_javascript(code: str) -> str`

Execute JavaScript code through Boa engine.

**Parameters**:
- `code`: JavaScript code string

**Returns**: Execution result string

**Raises**: `RuntimeError` if runtime not initialized or Boa disabled

```python
result = runtime.execute_javascript("Math.sqrt(16)")
```

###### `pyo3_version() -> str`

Get pyo3 version.

```python
version = runtime.pyo3_version()  # "0.22.0"
```

###### `boa_version() -> str`

Get Boa engine version.

```python
version = runtime.boa_version()  # "0.19.0"
```

###### `get_config() -> RuntimeConfig`

Get runtime configuration.

```python
config = runtime.get_config()
print(config.max_memory)
```

## Examples

Run the basic usage example:

```bash
python examples/basic_usage.py
```

## Testing

Run the test suite:

```bash
# Install test dependencies
pip install pytest pytest-cov

# Run all tests
pytest

# Run with coverage
pytest --cov=wasm_sdk_core --cov-report=html

# Run specific test file
pytest tests/test_runtime.py

# Run with verbose output
pytest -v
```

## Development

### Prerequisites

- Python 3.11 or later
- Rust toolchain (for building from source)
- maturin (build tool)

### Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install maturin pytest pytest-cov black isort mypy

# Build in development mode
maturin develop

# Run tests
pytest

# Format code
black python/ tests/
isort python/ tests/

# Type checking
mypy python/
```

### Project Structure

```
wasm-sdk-core-py/
├── src/              # Rust source files (pyo3 bindings)
├── python/           # Python source files
│   └── wasm_sdk_core/
├── examples/         # Usage examples
├── tests/            # pytest test files
├── Cargo.toml        # Rust dependencies
├── pyproject.toml    # Python project configuration
└── README.md         # This file
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `pyo3_enabled` | `bool` | `True` | Enable pyo3 Python integration |
| `boa_enabled` | `bool` | `True` | Enable Boa JavaScript engine |
| `max_memory` | `int` | `1073741824` | Maximum memory (bytes) |
| `wasm_support` | `bool` | `True` | Enable WebAssembly support |

## Architecture

The runtime is built on:

- **pyo3**: Rust bindings for Python
- **Boa Engine**: Rust-based JavaScript engine
- **WASM Integration**: Native WebAssembly module support
- **Python 3.11+**: Modern Python language features

## Requirements

- Python 3.11 or later
- Rust toolchain (for building from source)
- maturin (for building Python wheels)

## Building

### Development Build

```bash
maturin develop
```

### Release Build

```bash
maturin build --release
```

### Build Wheel

```bash
maturin build --release --out dist/
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/wasm-sdk/wasm-sdk-core-py.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Resources

- [pyo3 Documentation](https://pyo3.rs/)
- [Boa JavaScript Engine](https://github.com/boa-dev/boa)
- [WebAssembly](https://webassembly.org/)
- [maturin](https://github.com/PyO3/maturin)

## Support

For issues and questions, please open an issue on the GitHub repository.
