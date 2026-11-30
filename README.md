# riffy

[![PyPI version](https://img.shields.io/pypi/v/riffy.svg)](https://pypi.org/project/riffy/)
[![Python versions](https://img.shields.io/pypi/pyversions/riffy.svg)](https://pypi.org/project/riffy/)
[![CI](https://github.com/jmcmeen/riffy/actions/workflows/ci.yml/badge.svg)](https://github.com/jmcmeen/riffy/actions/workflows/ci.yml)
[![Docs](https://github.com/jmcmeen/riffy/actions/workflows/docs.yml/badge.svg)](https://jmcmeen.github.io/riffy/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Riffy provides a pure Python implementation for working with RIFF format files, with initial support for WAV audio files. The library is designed to have **zero external dependencies** while providing robust parsing capabilities for reading, modifying, and writing RIFF chunks.

## Features

- **Zero Dependencies**: Pure Python implementation with no external dependencies
- **WAV File Support**: Complete WAV file parsing with format validation
- **RIFF Chunk Management**: Access, add, replace, copy, and remove RIFF chunks
- **Chunk Modification & Writing**: Modify chunks in memory and write valid WAV files back to disk
- **Recorder Metadata**: Decode GUANO, RIFF INFO, Broadcast Wave `bext`, AudioMoth comments, Wildlife Acoustics WAMD, and iXML — with a unified `read_metadata()` view and a `python -m riffy` inspector
- **RF64 / BW64**: Read and write 64-bit large files above the 4 GB classic-WAV limit
- **Audio Metadata Extraction**: Extract sample rate, channels, bit depth, and duration
- **Format Validation**: Automatic validation of file format and integrity
- **Type Safety**: Full type hints (PEP 561 `py.typed`) for better IDE support and static analysis
- **Lightweight**: Minimal footprint, perfect for embedded systems or restricted environments

## Installation

### From PyPI

```bash
pip install riffy
```

### From Source

```bash
# Clone the repository
git clone https://github.com/jmcmeen/riffy.git
cd riffy

# Build the sdist and wheel into dist/ with uv, then install the wheel
uv build
pip install dist/riffy-*.whl
```

### For Development

Development uses [uv](https://docs.astral.sh/uv/), which creates the `.venv` and
installs riffy in editable mode with its dev tools:

```bash
make install   # uv sync --extra dev
```

## Quick Start

### Basic WAV File Parsing

```python
from riffy import WAVParser

# Parse a WAV file (parsing happens automatically on initialization)
parser = WAVParser("audio.wav")

# Access format information
info = parser.get_info()
print(f"Sample Rate: {info['format']['sample_rate']} Hz")
print(f"Channels: {info['format']['channels']}")
print(f"Bit Depth: {info['format']['bits_per_sample']} bits")
print(f"Duration: {info['duration_seconds']:.2f} seconds")
```

### Accessing RIFF Chunks

```python
from riffy import WAVParser

# Parsing happens automatically on initialization
parser = WAVParser("audio.wav")

# Access all chunks. Each ID maps to a list of occurrences, so a file may
# carry more than one chunk with the same ID (e.g. multiple LIST chunks).
for chunk_id, chunk_list in parser.chunks.items():
    for chunk in chunk_list:
        print(f"Chunk: {chunk_id}, Size: {chunk.size} bytes, Offset: {chunk.offset}")

# Access a specific chunk (first occurrence) via the convenience accessor
fmt_chunk = parser.get_chunk("fmt ")
if fmt_chunk is not None:
    print(f"Format chunk size: {fmt_chunk.size}")
```

### Working with Audio Data

```python
from riffy import WAVParser

# Parsing happens automatically on initialization
parser = WAVParser("audio.wav")

# Access raw audio data
audio_data = parser.audio_data
print(f"Audio data size: {len(audio_data)} bytes")

# Get sample count
info = parser.get_info()
print(f"Total samples: {info['sample_count']}")
```

### Exporting Chunks to Binary Files

```python
from riffy import WAVParser

# Parsing happens automatically on initialization
parser = WAVParser("audio.wav")

# Export raw audio data (most common use case)
bytes_written = parser.export_audio_data("raw_audio.bin")
print(f"Exported {bytes_written} bytes of audio data")

# Export specific chunks
parser.export_chunk("fmt ", "format_chunk.bin")
parser.export_chunk("data", "data_chunk.bin")

# List all available chunks before exporting. Each ID maps to a list of
# occurrences, so iterate the inner list.
chunks = parser.list_chunks()
for chunk_id, occurrences in chunks.items():
    for info in occurrences:
        print(f"Chunk '{chunk_id}': {info['size']} bytes at offset {info['offset']}")
```

### Modifying and Writing WAV Files

Riffy can modify chunks in memory and write a valid WAV file back to disk:

```python
from riffy import WAVParser

parser = WAVParser("audio.wav")

# Replace the audio data with new bytes
parser.replace_chunk("data", new_audio_bytes)

# Add a custom metadata chunk (IDs must be exactly 4 ASCII characters)
parser.add_chunk("INFO", b"Artist: Example\x00")

# set_chunk adds the chunk if missing, or replaces it if present
parser.set_chunk("NOTE", b"recorded 2026\x00")

# Copy a chunk from another file
other = WAVParser("other.wav")
parser.copy_chunk_from_parser("data", other)

# Write the modified file (overwrite=False refuses to clobber the source)
bytes_written = parser.write_wav("modified.wav")
print(f"Wrote {bytes_written} bytes")
```

> **Note:** `write_wav` keeps the file's chunk order and puts chunks you added after
> the existing ones, in the order you added them. An unedited parse/write round-trip
> of a well-formed classic WAV (correct sizes, padded, nothing after the last chunk)
> is byte-for-byte identical. See [Limitations](#limitations).

### Reading Recorder Metadata

Field recorders embed rich metadata inside the WAV container. One call surfaces
whichever standards a file contains:

```python
from riffy import read_metadata

meta = read_metadata("recording.wav")
print(meta.sources)  # e.g. ('guano',) or ('info', 'audiomoth')

if meta.guano is not None:
    print(meta.guano.timestamp)  # timezone-aware datetime
    print(meta.guano.loc_position)  # (lat, lon)
    print(meta.guano.make, meta.guano.model)

if meta.audiomoth is not None:
    print(meta.audiomoth.device_id, meta.audiomoth.gain)
```

Or drive riffy from the command line (standard library only). Installing the
package puts a `riffy` command on your PATH; `python -m riffy …` is equivalent.

```bash
# Read commands
riffy recording.wav                 # inspect metadata (human-readable; the default)
riffy inspect recording.wav --json  # JSON-serializable dump
riffy diff a.wav b.wav              # chunk + metadata differences (--json, --all)
riffy chunks recording.wav          # list every chunk with size and offset
riffy info recording.wav            # audio format and file details
riffy export recording.wav --audio out.raw           # export raw audio
riffy export recording.wav --chunk guan guan.bin     # export a chunk by ID

# Write commands — a DRY RUN by default; add --apply to write.
# Writes are atomic; --backup keeps a .bak, --force-rf64 emits the large-file form.
riffy set recording.wav --guano 'Make=Riffy' --guano 'WA|Prefix=SITE7' --apply
riffy set recording.wav --info 'IART=Field Team' --remove-info ICMT --apply
riffy set recording.wav --bext 'description=Dawn chorus' --bext 'version=2' --apply
riffy set recording.wav --wamd 'GPS=10.318 -84.074' --apply   # Wildlife Acoustics WAMD
riffy chunk add recording.wav NOTE note.bin --apply --backup
riffy chunk copy recording.wav guan --from other.wav --apply
riffy chunk remove recording.wav guan --apply
```

riffy decodes GUANO, RIFF INFO, Broadcast Wave `bext`, AudioMoth comments,
Wildlife Acoustics WAMD, and iXML. See the
[Recorder Metadata guide](https://jmcmeen.github.io/riffy/metadata/)
for typed read/write examples and the device-support matrix, and the
[CLI reference](https://jmcmeen.github.io/riffy/cli/) for every subcommand.

### Getting Detailed File Information

```python
from riffy import WAVParser
import json

# Parsing happens automatically on initialization
parser = WAVParser("audio.wav")
info = parser.get_info()

# Pretty print all information
print(json.dumps(info, indent=2))
```

Output example:

```json
{
  "file_path": "/path/to/audio.wav",
  "file_size": 1234567,
  "format": {
    "audio_format": 1,
    "channels": 2,
    "sample_rate": 44100,
    "byte_rate": 176400,
    "block_align": 4,
    "bits_per_sample": 16,
    "is_pcm": true
  },
  "duration_seconds": 3.5,
  "audio_data_size": 617400,
  "sample_count": 154350,
  "chunks": {
    "fmt ": [16],
    "data": [617400]
  }
}
```

## Supported Formats

Currently, Riffy supports:

- **WAV Files**: integer PCM (8–32 bit) and IEEE float (32/64 bit), plain or `WAVE_FORMAT_EXTENSIBLE` (24-bit and multichannel recorder files)
- **RF64 / BW64**: 64-bit large files (above 4 GB) via the `ds64` chunk, read and write
- **RIFF Chunks**: Standard chunk parsing, modification, and writing for WAV files
- **Recorder Metadata**: GUANO, RIFF INFO, Broadcast Wave `bext`, Wildlife Acoustics WAMD (read/write), AudioMoth comments (read-only), and iXML (read-only)

### Planned Support

- AVI files
- WebP images
- Additional WAV compression formats

## Limitations

- **Uncompressed only**: compressed WAV formats (ADPCM, A-law, mu-law, MP3-in-WAV, …), and extensible files with any other subformat, are rejected with `UnsupportedFormatError`.
- **Memory**: by default the whole file, audio included, is read into memory.
  Pass `read_audio=False` to `WAVParser` to read only the headers and stream
  the audio when writing or exporting; the metadata readers and CLI do this.
- **Multiple chunks per ID**: `chunks` maps each chunk ID to a list of every
  occurrence in file order, so files containing multiple chunks with the same ID
  (e.g. several `LIST` chunks) preserve all of them. Use `get_chunk(id)` for the
  common single-occurrence case.
- **Chunk ordering on write**: `write_wav` keeps the file's chunk order, with added
  chunks after the existing ones. It does move `fmt ` ahead of `data` if a file has
  them the other way round, recomputes sizes and padding, and drops bytes after the
  last chunk, so a malformed file isn't reproduced byte for byte. The RF64/BW64 form
  is used only when a size crosses the 4 GB limit (or with `force_rf64`); a leading
  `JUNK` chunk sized for `ds64` is then replaced by it.
- **AudioMoth parsing is best-effort**: the comment format is undocumented and
  firmware-dependent. riffy decodes each field independently (partial extraction)
  and always keeps the raw comment string; newer firmware may leave some fields
  unparsed.

## Requirements

- Python 3.11 or higher
- No external dependencies!

## Development

The `Makefile` wraps each task in `uv run`, so there is no virtualenv to
activate (`make help` lists every target):

```bash
make install    # uv sync --extra dev
make check      # lint + format check + type-check + tests (the CI gate)
make test       # run the test suite
make coverage   # tests with a coverage report
make lint       # ruff check
make fmt        # ruff check --fix, then ruff format
make typecheck  # mypy
```

To run a tool directly, prefix it with `uv run`, e.g. `uv run pytest -k guano`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contributor guide.

### Building the Docs

```bash
make docs-serve   # preview locally at http://127.0.0.1:8000
make docs         # strict build into site/
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before
opening a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## References

- RIFF format specification: [Microsoft RIFF Specification](https://learn.microsoft.com/en-us/windows/win32/xaudio2/resource-interchange-file-format--riff-)
- WAV format specification: [WAV Audio File Format](http://soundfile.sapp.org/doc/WaveFormat/)

## Support

For bugs, feature requests, or questions, please [open an issue](https://github.com/jmcmeen/riffy/issues).
