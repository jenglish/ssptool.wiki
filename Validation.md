## Validation

```
ssptool validate --datadir=...
```

Validates all OpenControl artefacts in the specified `--datadir`
against the [json-schema] definitions in `lib/opencontrol/schemas.js`.

## Referential Integrity 

```
ssptool refcheck --datadir=...
```

Checks referential integrity of the OpenControl data:

- All Controls referenced by Component.satisfies entries
- All Controls listed in any Certification

Issues a warning on stderr for each missing referent.

[json-schema]: http://json-schema.org/