# Command Line Interface

Usage:

- `ssptool server`: run preview server
- `ssptool validate`: validate OpenControl data (see [[Validation|Validation]])
- `ssptool refcheck`: check referential integrity (see [[Validation|Validation]])
- `ssptool report _reportid_`: generate report (see [[Reports|Reports]])

Options:
- `--config <file>` -- specify configuration file
- `--datadir <dir>` -- specify path to OpenControl data
- `--docdir <dir>` -- path to Markdown documents

Defaults are `--datadir=./opencontrols`, `--docdir=./markdowns`,
as per `compliance-masonry` conventions.

At present the only options available in the `--config` file are `datadir` and `docdir`,
so it might seem kinda pointless, but this is expected to be greatly expanded in the near future.
