*(Since: coming in 0.5.0 release)*

Complete documents are assembled from [[Pages]], [[Reports]] and generators. Document contents are specified in the config file; for example:

```yaml
datadir: ./opencontrols
docdir: ./pages
documents:
  SSP:
    title: "System Security Plan"
    contents:
      - page: ssp-intro.md
      - page: system-description.md
      - page: designated-contacts.md
      - title: Security Controls
        generate: controls
      - title: System Components
        generate: components
      - title: Conclusion and action items
        page: ssp-conclusion.md
      - title: Appendix - Compliance Report
        report: completion
          params:
            profile: FedRAMP-low
```
Then at the command-line, run

```/bin/sh
ssptool document SSP > SSP.html
```
Output is a single ginormous (currently unstyled) HTML file.

Multiple documents may be defined.
For example you might want to generate tailored System Security Plans for different audiences,
administrator or employee handbooks, etc.

Printing is still an open issue.

## Section types

Each section has a *type*, a *title*, and a recursive list of *contents*
Available page types are:

### Plain pages (`generate: page`)

- Specify `page:` *pageid.md* in the config file
- title: is taken from page metadata if not specified
- `generate: page` is implied if `page:` is specified.

### Reports (`generate: report`) (not yet implemented)

### Security Controls (`generate: controls`)

- Specify `profile:` *profileid* where *profileid* is the name of a certification.
- Generates a subsection for each satisfied control in the profile

### System Components (`generate: components`)

- Generates a subsection for each component found.
