## Extensions to OpenControl data model

### Nested narrative sections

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

