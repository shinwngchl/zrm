# Changelog

## v0.1.1 (2026-12)

Maintenance release so that the JSON-LD files can be expanded by a JSON-LD 1.1 processor.

### Context (schema/context/zrmref.jsonld)
- Added `"@version": 1.1`.
- `DefinedTerm` now carries a type-scoped context: directly under a `DefinedTerm`, `description` is read as `zrm:annotation`; in nested nodes (Bibl, Article, Note, etc.) it remains `schema:description`.
- Defined previously undefined terms: `Class` (`zrm:Category`), `ScholarlyHypothesis`, `Note`, `source` (`dcterms:source`).

### Data (data/json-ld/*.jsonld)
- `@context` now points to the version-pinned GitHub Pages URL
  `https://shinwngchl.github.io/zrm/schema/context/v0.1.1/zrmref.jsonld`.
- Fixed `@type` values: `.Bibl` → `Bibl`; `note` → `Note` (as a type).
- Fixed `@id` values: `##p63r03` → `#p63r03`; `#p61r11` → `#p61l11`.
- Corrected the life dates of Kūkai: `774-885` → `774-835`.
- `金剛頂経一字頂輪王儀軌音義`: `@id` changed to `sat:T0958`.
- Added CiNii Research identifiers (`@id`) to 吉田(1954a:78) and 池田他(1988), and `author` to 吉田(1955:74).

### Repository
- Added LICENSE (CC BY 4.0).
- Added `schema/context/v0.1.1/` (frozen copy of the context for this version); `schema/context/zrmref.jsonld` always holds the latest version.
- Added `.zenodo.json` (resource type, license, creator metadata for Zenodo).
