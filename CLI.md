# Command Line Interface

## Usage:
- `ssptool server`: run preview server
- `ssptool validate`: validate OpenControl data (see [[Validation]])
- `ssptool refcheck`: check referential integrity (see [[Validation]])
- `ssptool report _reportid_`: generate report (see [[Reports]])
- `ssptool document _documentid_`: generate document (see [[Documents]])

## Options:
- `--config <file>` -- specify configuration file
- `--datadir <dir>` -- specify path to OpenControl data
- `--docdir <dir>` -- path to Markdown documents

Defaults are `--datadir=./opencontrols`, `--docdir=./markdowns`,
as per `compliance-masonry` conventions.
