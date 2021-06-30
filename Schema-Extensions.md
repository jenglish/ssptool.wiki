## Extensions to OpenControl data model

`ssptool` includes [JSON schema](https://json-schema.org/) translations of the OpenControl kwalify schemas,
including a few extensions to the base data model.

**TIP:** visit https://json-schema.app/ and point it at the web application `/schemas/` route to browse:
- `/schemas/component.json`
- `/schemas/standard.json`
- `/schemas/certification.json`
- `/schemas/page.json`

### Control mappings

_(added in: v0.4.5)_

The OpenControl schema for Certifications represents a subset of Controls drawn from one or more Standards as a dictionary with empty values:
```
standards:
  NIST-800-171r1:
    3.1.1: {}
    3.1.2: {}
    3.1.3: {}
    ...
```
SSPTOOL extends this schema to support control mappings, whereby a Control in one Standard may be mapped to one or more Controls in another (for example mapping NIST 800-171 requirements to NIST 800-53 controls):
```
standards:
  NIST-800-171r1:
    3.1.1: 
      mapping:
        NIST-800-53:
          - AC-2
          - AC-3
          - AC-17
    3.1.2: 
      mapping:
        NIST-800-53:
          - AC-2
          - AC-3
          - AC-17
    3.1.3:
      mapping:
        NIST-800-53:
          - AC-4
    ...
```
SSPTOOL interprets this as: any Component which satisfies any of NIST-800-53 `AC-2`, `AC-3`, or `AC-17` _may be relevant_ to NIST-800-171r1 `3.1.1` and `3.1.2`.

### ~Nested narrative sections~

_(added in: v0.4.2)_

_(to be removed: not really needed, control descriptions are interpreted as Markdown as of v0.5.0)_

The OpenControl schema for controls only contains a
single, text-valued `description` field.

The SSPTOOL schema also supports a `narrative` field,
similar to that used in `component.satisfies` lists,
containing a list of key/text pairs.
Additionally, narratives may be nested to arbitrary depth.

So instead of:

```
AC-1:
  name: Access Control Policy and Procedures
  description: < ... huge wodge of undiscriminated text ... >
```

you may use:

```
AC-1:
  name: Access Control Policy and Procedures
  narrative:
    - key: AC-1a
      text: ... well-structured wodge of text ...
      narrative:
        - key: AC-1a.1
	  text: ... broken up into items, subitems, subsubitems ....
	- key: AC-1a.2
	  text: ...
    - key: AC-1b
      text: ...
    ...
```
