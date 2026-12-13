# Catalog Format: TCAT and TMPL

This is the published interface Praxis Hub Manager (PHM) consumes. PHM reads only what is described here, fetched from `rubrical-works/idpf-templates` releases. It never reads this repository's internals. PHM's side of the contract is `rubrical-worker/px-manager#1405`.

Two artifacts make up the interface:

| Artifact | What it is | Schema |
|---|---|---|
| **TCAT** | The template catalog: one file listing every published template | `schemas/tcat.schema.json` |
| **TMPL** | One template package per template, published as a release asset | Described below; package contents in `docs/template-format.md` |

## TCAT

A TCAT is a JSON object with three fields:

| Field | Type | Meaning |
|---|---|---|
| `formatVersion` | integer, `3` | Version of this catalog format, `3` for every catalog (see [Format versions](#format-versions)). A consumer that does not recognize it stops (see `TCAT_UNKNOWN_FORMAT_VERSION`). |
| `contentHash` | 64 lowercase hex characters | SHA-256 over the canonical JSON of the entries, which are listed by `id`. Equal values mean an identical catalog (see [Freshness](#freshness)). |
| `entries` | array | One entry per published template, sorted by `id`. An empty array is valid: a catalog whose last template was retired. |

### Entry fields

Every entry carries all of the following, except the fields marked optional:

| Field | Type | Meaning |
|---|---|---|
| `id` | kebab-case string | Stable template identifier, unique within the catalog |
| `displayName` | string | Name shown in the template chooser |
| `description` | string | One-paragraph summary shown in the chooser |
| `archetype` | kebab-case string | The application-shape category the template belongs to |
| `version` | semver string | The template's version. A semver pre-release part (`0.1.0-beta`) marks the template pre-release (see [Releases and pre-release templates](#releases-and-pre-release-templates)) |
| `minFrameworkVersion` | semver string | Oldest IDPF framework version the template validates against |
| `asset` | object | The TMPL release asset this entry downloads |
| `combinations` | non-empty array | Every stack combination the template permits, with its verification status |
| `host` | object | The host setup skill the template selects, and the OSes it is verified on |
| `baseProposalLevel` | `none` \| `hello-world` \| `partial` \| `fully-realized` | How complete the template's base proposal is |
| `deprecated` | object, optional | Present only when the entry is deprecated. Introduced by format 2 |
| `facets` | object, optional | The stack facts the build derives for the entry: the union of its combinations' `facets` (see [Facets](#facets)) |
| `archetypeInfo` | object, optional | The display data of the entry's `archetype`, which the build resolves from `catalog/archetypes.json` (see [Archetype info and family](#archetype-info-and-family)) |
| `family` | kebab-case string, optional | The id of the family of related templates the entry belongs to, as its catalog entry authors it (see [Archetype info and family](#archetype-info-and-family)) |

`asset` has two fields:

| Field | Type | Meaning |
|---|---|---|
| `name` | string | File name of the release asset on the `idpf-templates` release |
| `sha256` | 64 lowercase hex characters | SHA-256 of that asset; the consumer verifies it before using the asset |

`deprecated`, when present, has two fields:

| Field | Type | Meaning |
|---|---|---|
| `reason` | string, required | Why the template is deprecated. Never empty or whitespace only |
| `replacedBy` | kebab-case string, optional | Id of the listed template that replaces this one. Never the deprecated template itself |

### Coverage and completeness

The chooser must never imply coverage the template does not have. Three entry fields say what has actually been verified.

Each item of `combinations`:

| Field | Type | Meaning |
|---|---|---|
| `choices` | object of answer values, keyed by question id | The stack choices that make up this combination |
| `status` | `verified` \| `untested` | `verified`: exercised end to end. `untested`: permitted by the template's questions, never exercised |
| `facets` | object, optional | The stack facts the build derives for this combination (see [Facets](#facets)) |

`host`:

| Field | Type | Meaning |
|---|---|---|
| `setupSkill` | string or `null` | The host setup skill the template selects, or `null` when it selects none |
| `verifiedOs` | array of `windows` \| `macos` \| `linux` | Host operating systems the setup skill is verified on. Must be non-empty when `setupSkill` is set |

`baseProposalLevel` is one of `none`, `hello-world`, `partial` or `fully-realized`. A template at level `none` writes nothing to `Proposal/`, and its entry still shows the level.

### Facets

The build derives `facets` from the authored catalog; no author writes it. Each combination's `facets` holds the facet values its `choices` map to in `catalog/facets.json` (one choice value may map to several), the values of the catalog entry's authored `fixedFacets`, and the parent of every one of those values, followed to the top. The entry's `facets` is the union of its combinations' `facets`. A build that derives facets lists an entry's `combinations` in a fixed order, so the `contentHash` does not depend on the order the author wrote them in.

A `facets` object always carries all six keys. Each is an array of value ids from `catalog/facets.json`, sorted by id, each value once, and empty when there is none:

| Field | Values |
|---|---|
| `languages` | Programming languages (`javascript`, `python`, ...) |
| `frameworks` | Application frameworks and engines (`astro`, `flask`, `godot`, ...) |
| `platforms` | Target platforms (`web`, `android`, `ios`) |
| `deploy` | Deployment targets (`vercel`, `render`, `railway`) |
| `databases` | Databases (`postgresql`, `sqlite`) |
| `testing` | Test frameworks (`gut`, `gdunit4`, `maestro`, `detox`) |

### Archetype info and family

The build resolves `archetypeInfo` from the row for the entry's `archetype` in `catalog/archetypes.json`; no author writes it. It has exactly three fields, so a chooser can name and sort archetypes without a copy of the registry:

| Field | Type | Meaning |
|---|---|---|
| `displayName` | string | The name a picker shows for the archetype |
| `description` | string | One sentence on what the archetype builds |
| `order` | integer, 1 or more | The archetype's sort position in a picker, ascending |

A deprecated entry carries its `archetypeInfo` too. Because `archetypeInfo` is part of the entry, the `contentHash` covers it: renaming an archetype in the registry changes the hash.

`family` is authored on the catalog entry and published as written; an entry without one has no `family` key. The catalog validator (#181) refuses a `family` that is not a kebab-case id, one no other catalog entry shares, and one whose members' templates differ in `archetype`; a deprecated or pre-release entry counts as a member.

`facets`, `archetypeInfo` and `family` are format 3 fields (see [Format versions](#format-versions)). The schema keeps each optional, so a TCAT validates with or without them; a release build gives every entry `facets` and `archetypeInfo`, and `family` only when the catalog entry authors one.

Unknown fields are rejected by the schema. A consumer can therefore treat any field it does not recognize as a sign of a newer `formatVersion`, not as optional data.

## Compression

The published TCAT is a **gzip**-compressed JSON file. The consumer downloads it, verifies its SHA-256, decompresses it and validates the JSON against the schema.

The format was chosen against three criteria:

| Criterion | gzip | brotli | zstd | zip |
|---|---|---|---|---|
| Tooling available in PHM's runtime (Electron, Node ≥20) | Built into Node's `zlib` | Built into `zlib` | Not in Node 20's `zlib` | Through `adm-zip`, already a PHM dependency |
| Streaming support | Yes (`zlib.createGunzip`) | Yes | Yes | No: the central directory sits at the end of the file |
| Per-artifact SHA-256 verification | SHA-256 over the compressed bytes; the header's OS byte is pinned so the same TCAT gives the same bytes on every host | Same, but the stream has no magic number, so a publish step cannot tell a compressed file from a plain one | Same | Same |

gzip is the only option that passes all three with nothing beyond Node's standard library. Its two-byte magic number (`1f 8b`) is also how the publish step refuses an uncompressed TCAT.

## Freshness

A consumer keeps its last TCAT in a cache, together with two values: the tag of the `idpf-templates` release it came from, and that TCAT's `contentHash`. To decide whether its cache is current:

1. **Compare release tags.** Read the latest release's metadata (one API call, no asset download). If its tag equals the cached tag, the cache is current. Stop here: no download.
2. **Compare content hashes.** If the tag differs, download the TCAT, verify and decompress it, and compare its `contentHash` with the cached one. If they are equal, the release changed nothing in the catalog: keep the cache and record the new tag. If they differ, replace the cache.

`contentHash` is computed over the entries sorted by `id`, with object keys in sorted order, so it depends only on what the catalog says. Reordering entries does not change it; changing any field of any entry does. The canonical JSON omits an object key whose value is undefined and writes an undefined array item as `null`, as `JSON.stringify` does, so a consumer can recompute `contentHash` from the published TCAT. Step 1 keeps the common case to one metadata call. Step 2 keeps a release that only touched other assets from invalidating the cache.

## Releases and pre-release templates

There is one release stream, and every `idpf-templates` release is a production release. Each carries its own complete TCAT. A consumer reads the **newest release**: the highest semver among releases that are not drafts. There is no release-level pre-release channel and no setting that chooses between channels.

A **template** can be pre-release. Its entry's `version` then has a semver pre-release part: any suffix counts (`-alpha`, `-beta.2`, `-rc.1`), and authors use `-beta` by convention. A pre-release template is published like any other, in the same release and TCAT:

| Template `version` | The consumer |
|---|---|
| No pre-release part (`1.2.0`) | Lists it as usual |
| Has a pre-release part (`0.1.0-beta`) | Lists it **with a "Pre-release" label**. It is not hidden, filtered or behind a setting; the user sees the label and decides |

A patch bump releases a pre-release template by dropping the suffix (`0.1.0-beta` → `0.1.0`), so the next release lists it without the label. The reasoning is in `Construction/Design-Decisions/2026-11-20-one-release-stream-and-pre-release-templates.md`.

## TMPL

A TMPL is a single release asset on an `idpf-templates` release. Its name and SHA-256 come from the TCAT entry that lists it. A consumer:

1. Finds the release asset named by `asset.name`. If it is absent, it stops with `TMPL_ASSET_MISSING`.
2. Downloads it and computes its SHA-256. If that differs from `asset.sha256`, it stops with `TMPL_SHA_MISMATCH` and uses nothing from the download.
3. Decompresses it and reads the template package it contains. The package's contents are defined in `docs/template-format.md`. If it does not decompress as gzip or is not JSON, the consumer stops with `TMPL_CORRUPT`.
4. Checks every `files[].path` against the path rule in `docs/template-format.md` (§ File paths) before writing any file. If one breaks it, the consumer stops with `TMPL_UNSAFE_PATH` and writes nothing. The build refuses such a template, so a published TMPL should never carry one; the check does not rely on that.

A TMPL asset is named `tmpl-<id>-<version>.json.gz`. It is gzip, with the gzip header's OS byte pinned like the TCAT's, over canonical JSON (object keys sorted):

```json
{
  "formatVersion": 1,
  "manifest": { "id": "static-site", "version": "1.0.0", "...": "the template.json" },
  "files": [
    { "path": "CHARTER.md", "content": "# Project Charter: [[projectName]]\n" }
  ]
}
```

`files` lists every file under the package's `files/` tree, sorted by path. A consumer writes each one into the new project after substitution. The same template version always produces the same bytes and the same SHA-256. Gzip over JSON was chosen over a tar archive because tar output differs between implementations (GNU tar on CI, bsdtar on Windows), which would make the SHA-256 depend on the host.

A TMPL is used whole or not at all. No step above leaves part of a template written.

## Format versions

| `formatVersion` | Emitted when | Adds |
|---|---|---|
| `1` | No longer emitted | The fields under [Entry fields](#entry-fields), without `deprecated` |
| `2` | No longer emitted | The entry's `deprecated` object: `reason` (required) and `replacedBy` (optional) |
| `3` | Every catalog | The entry's `facets` and each combination's `facets` (see [Facets](#facets)), the entry's `archetypeInfo` and `family` (see [Archetype info and family](#archetype-info-and-family)), alongside format 2's `deprecated` object |

The build emits format 3 for every catalog, whether or not an entry is deprecated. Formats 1 and 2 are no longer emitted. Format 2 was emitted only for a catalog carrying a deprecation, so that a catalog needing nothing new stayed readable by a consumer that knew only format 1. Format 3 cannot be keyed on content that way: `facets` and `archetypeInfo` appear on every entry, so no format 3 catalog is readable by a consumer that knows only formats 1 and 2. Such a consumer stops on the version (`TCAT_UNKNOWN_FORMAT_VERSION`) instead of failing on an unknown field. The reasoning is in `Construction/Design-Decisions/2026-12-11-build-derived-facet-mapping.md`.

A format 3 consumer reads `deprecated` as a format 2 consumer does (below), and may filter and group entries by their `facets`, name and sort archetypes by `archetypeInfo`, and group related templates by `family`.

### Facet vocabulary

The facet values a TCAT names come from the facet vocabulary, `catalog/facets.json` (schema `schemas/facets.schema.json`). It is authored in this repository and is not itself published: a consumer reads only the derived `facets` on each entry. The vocabulary has two parts:

- `keys`: for each of the six facet keys, the values it allows, by id. A value carries a `displayName` and may carry a `parent`, another facet value (a `key` and a `value`). A framework's `parent` is the language it is written in, so `astro` has the parent `javascript` under `languages`. The build adds the parent of every value it derives, and the parent's parent, up to a value with none.
- `mappings`: for each question id, the facet values each answer value maps to. One answer value may map to several facet values. Every choice value a combination uses must have a mapping; the build stops with `FACET_VALUE_UNMAPPED` when one does not, and with `FACET_VALUE_UNKNOWN` when a mapping or a `parent` names a value `keys` does not define.

A catalog entry may also author `fixedFacets`, facet values that hold for every combination whatever the answers (for example `godot` under `frameworks` for a template that asks no framework question). They are added to each combination's `facets` with their parents. `fixedFacets` is an input to the derivation, never a TCAT field.

### Archetype registry

The archetype registry, `catalog/archetypes.json` (schema `schemas/archetypes.schema.json`), lists every archetype a template may name. Each row, keyed by archetype id, carries the `displayName`, `description` and `order` that the build copies into the `archetypeInfo` of every entry with that `archetype`. A template whose `archetype` has no row stops the build with `ARCHETYPE_UNREGISTERED`. The registry is authored in this repository and is not itself published: a consumer reads only `archetypeInfo`. Because the `contentHash` covers `archetypeInfo`, editing a registry row changes the hash of every catalog listing that archetype.

### Deprecation

A deprecated template is still published. Its entry stays in the TCAT with its `asset`, and its TMPL asset is uploaded and verified like any other, so a project that already uses it can still fetch it. A consumer that reads format 2 or 3:

- does not offer an entry carrying `deprecated` to new projects;
- may show `deprecated.reason`, and, when `deprecated.replacedBy` is set, point to that listed template instead.

A template that should not be published at all is not deprecated but removed from the catalog: with no `catalog/entries/<id>.json` it is a draft, and neither its entry nor its asset is in the release.

The first format 3 release is held until a `px-manager` release reads format 3, or until it is confirmed that no PHM release reads the catalog (#186). A consumer that meets an unrecognized `formatVersion` stops with `TCAT_UNKNOWN_FORMAT_VERSION`.

## Versioning

- `formatVersion` changes only when a change would make an existing consumer read a TCAT wrongly. Adding a required field is such a change.
- A template's `version` changes whenever its TMPL asset changes. Its SHA-256 changes with it.

## Error contract

These are the errors a consumer reports while reading the interface. Each is a stop: the consumer uses nothing from the artifact that raised it.

| Code | Condition | Consumer action |
|---|---|---|
| `TCAT_UNKNOWN_FORMAT_VERSION` | The TCAT's `formatVersion` is one the consumer does not recognize, or the TCAT does not validate against the schema for its stated format | Stop; report that a newer catalog format needs a newer consumer |
| `TCAT_CORRUPT` | The TCAT does not decompress as gzip, or its content is not JSON | Stop; report that the catalog download is damaged and can be retried |
| `TMPL_ASSET_MISSING` | The release asset named by `asset.name` is not found on the release | Stop; report the template id and asset name |
| `TMPL_CORRUPT` | The downloaded TMPL asset does not decompress as gzip, or its content is not JSON | Stop; discard the download; report the template id |
| `TMPL_SHA_MISMATCH` | The downloaded asset's SHA-256 differs from `asset.sha256` | Stop; discard the download; report the template id, expected and actual SHA-256 |
| `TMPL_UNSAFE_PATH` | A `files[].path` in the TMPL breaks the path rule in `docs/template-format.md`: it is absolute, has a drive letter or a backslash, has an empty, `.` or `..` segment, or resolves outside the project root | Stop; discard the download; write nothing; report the template id and the offending path |

### Build errors

The release build (`scripts/build-release.js`) stops with these codes while deriving `facets` and resolving `archetypeInfo` (see [Facets](#facets) and [Archetype info and family](#archetype-info-and-family)). A consumer never sees them: each stops the build before anything is written, so no TCAT or TMPL asset is published. The Catalog Explorer's TCAT preview reports the same code as its refusal. The catalog validator loads the two files the same way and stops with the same `VOCABULARY_*` and `REGISTRY_*` codes; each other failure below it reports first as a named problem (#181), so the release is refused with `RELEASE_INVALID` before the build reaches it.

| Code | Condition | Build action |
|---|---|---|
| `VOCABULARY_MISSING` | `catalog/facets.json` is missing or cannot be read | Stop; write no asset; report the file and why it failed |
| `VOCABULARY_NOT_JSON` | `catalog/facets.json` is not valid JSON | Stop; write no asset; report the file and why it failed |
| `VOCABULARY_INVALID` | `catalog/facets.json` does not validate against `schemas/facets.schema.json` | Stop; write no asset; report the file and why it failed |
| `REGISTRY_MISSING` | `catalog/archetypes.json` is missing or cannot be read | Stop; write no asset; report the file and why it failed |
| `REGISTRY_NOT_JSON` | `catalog/archetypes.json` is not valid JSON | Stop; write no asset; report the file and why it failed |
| `REGISTRY_INVALID` | `catalog/archetypes.json` does not validate against `schemas/archetypes.schema.json` | Stop; write no asset; report the file and why it failed |
| `FACET_VALUE_UNMAPPED` | A combination choice value has no mapping under its question id in `catalog/facets.json`. The catalog validator reports it as a `facet-choice-unmapped` problem first | Stop; write no asset; report the file, the catalog entry, the question id and the value |
| `FACET_VALUE_UNKNOWN` | A mapping or a parent names a facet value that `catalog/facets.json` does not define. The catalog validator reports it as a `facet-value-unknown` or `facet-parent-unknown` problem first | Stop; write no asset; report the file, the catalog entry and the value |
| `FIXED_FACETS_INVALID` | A catalog entry's `fixedFacets` is not an object of value-id arrays, or names a key or value `catalog/facets.json` does not define. The catalog validator reports it as a `fixed-facets-invalid` problem first | Stop; write no asset; report the file, the catalog entry and the value |
| `ARCHETYPE_UNREGISTERED` | A template's `archetype` has no row in `catalog/archetypes.json`. The catalog validator reports it as an `archetype-unregistered` problem first | Stop; write no asset; report the catalog entry and the archetype |
| `ARCHETYPE_INFO_AUTHORED` | A catalog entry carries `archetypeInfo`, which only the build resolves. The catalog validator reports it as a `tcat-schema` problem first, so the release is refused | Stop; write no asset; report the catalog entry |
| `FACETS_AUTHORED` | A catalog entry, or one of its combinations, carries `facets`, which only the build derives. The catalog validator reports it as a `tcat-schema` problem first, so the release is refused | Stop; write no asset; report the catalog entry and, for a combination, its index |
