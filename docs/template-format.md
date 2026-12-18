# Template Format: the TMPL Package

A TMPL is the release asset a TCAT entry points at (see `docs/catalog-format.md`). Unpacked, it holds a template package whose root file is `template.json`, the **template manifest**, validated by `schemas/tmpl.schema.json`. The manifest says what the template is and which questions it asks. The other files in the package are what the template writes into a new project.

## Package layout

```text
template.json      the manifest (below)
files/             written into the new project at the same relative paths
  CHARTER.md
  framework-config.json
  .gitignore
  .npmrc
  Project/           Architecture.md, Constraints.md, Test-Strategy.md
  Construction/      README.md, and Test-Plans/, Design-Decisions/, Tech-Debt/,
                     Reports/Daily-Logs/, Reports/Stats/, each with a .gitkeep
  Transition/        Deployment-Guide.md, Runbook.md, User-Documentation.md
  ...
```

Every file under `files/` is written into the project with its substitution points filled (see [Substitution](#substitution)).

### File paths

A file's path relative to `files/` is the path it is written to in the project, and the TMPL lists it as `files[].path` (see `docs/catalog-format.md`). Every such path follows one rule:

- it is relative, with no leading slash and no drive letter (`C:`);
- it uses forward slashes only, never a backslash;
- it has no empty, `.` or `..` segment;
- it resolves inside the project root.

`notes/todo.md` follows the rule; `../outside/notes.md`, `/etc/x`, `C:/x`, `a//b.md` and `./a.md` do not.

The template validator (`scripts/validators/template.js`, rule `unsafe-path`) refuses a package with a path that breaks the rule, before it reads any file, so the build never publishes such a TMPL. The same check (`unsafePathReason`) guards the authoring stage's writes.

### Setup the payload performs

A new project arrives with the setup `/charter` performs in Inception Mode (framework 0.119.0), so the first session does not have to run it. The template validator refuses a payload that lacks any of it:

| Rule | What the payload must carry |
|---|---|
| `setup-npmrc` | `.npmrc` setting `min-release-age=7` and `ignore-scripts=true`, the framework's dependency cooldown, in every template whatever its language |
| `setup-directory` | Each lifecycle directory `/charter` Process step 1 creates (`Project/`, `Construction/Test-Plans/`, `Construction/Design-Decisions/`, `Construction/Tech-Debt/`, `Construction/Reports/Daily-Logs/`, `Construction/Reports/Stats/`, `Transition/`), held by a `.gitkeep` or an artifact |
| `setup-artifact` | The `Project/` documents, `Construction/README.md` and the `Transition/` artifacts listed above |
| `setup-artifact-unfilled` | Each of those documents, rendered from `fixture.json`, with no placeholder left: nothing the charter contract's placeholder rule matches, no `TODO: Fill in`, and no bracketed slot copied from the framework's artifact skeletons |
| `setup-inception` | No `Inception/` directory: charter contract version 2 moved its documents to `Project/` |
| `setup-retired-file` | None of the files charter contract version 2 retired: `domain-entities.json`, `Charter-Details.md`, `Tech-Stack.md`, `Scope-Boundaries.md`, `Milestones.md` |

The documents are written in the intent voice `/charter` uses at inception, from the template's own stack, and say `TBD` for detail no answer supplies. The definitions live in `scripts/template/setup-actions.js`; the authoring scaffold writes a stub of each.

## Manifest

| Field | Type | Meaning |
|---|---|---|
| `formatVersion` | integer, currently `1` | Version of the manifest format |
| `id` | kebab-case string | Template id; equals the `id` of the TCAT entry that lists it |
| `version` | semver string | Template version; equals the TCAT entry's `version` |
| `archetype` | kebab-case string | The application-shape category |
| `minFrameworkVersion` | semver string | Oldest IDPF framework version the template validates against |
| `questions` | array | The question set, in the order PHM asks it |
| `setup` | object | What setup the template completes and what it leaves to the user (see [Setup declaration](#setup-declaration)) |
| `baseProposal` | object | The template's base proposal, if any (see [Base proposal](#base-proposal)) |
| `derived` | object | Optional: values computed from one answer (see [Derived values](#derived-values)) |

## Questions

A template asks only the decisions the framework's own inference cannot make. Everything else, such as tech signals and active domains, is inferred and never asked.

Every question belongs to one of five axes:

| Axis | Covers |
|---|---|
| `Stack` | Languages, frameworks, platforms, data stores, deployment targets |
| `Features` | What the application does: project name, description, optional capabilities |
| `Quality` | Test frameworks and verification choices |
| `Process` | How much process ceremony the project carries |
| `Host` | The developer machine's toolchain, answered for a host setup skill |

### Question fields

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | camelCase id; the key its answer is recorded under |
| `axis` | yes | One of the five axes |
| `prompt` | yes | The question as PHM asks it |
| `type` | yes | `enum` (choose one of `options`) or `text` (free text) |
| `options` | for `enum` | The values the question accepts |
| `default` | no | The value pre-selected when the question is asked. A question may have none |
| `when` | no | The condition under which the question is shown |
| `fallback` | with `when` | The value the question takes when its condition hides it. For an `enum` question it must be one of `options` |
| `hostKey` | no | `Host` questions only: the key the selected host setup skill reads this answer under. The answers file records the answer at `host.<skill>.<hostKey>`, so the skill does not ask again. It must not name a folder or file (a key ending in `Root`, `Dir`, `Directory`, `Path` or `Folder`): a template never asks for an absolute path, see [No absolute paths](#no-absolute-paths) |

`when` has two fields. Exactly one of the first two is set:

| Field | Meaning |
|---|---|
| `question` | Id of another question in the same set |
| `signal` | Name of a framework inference signal |
| `in` | The values for which the question is shown |

### Resolution

Every question resolves to exactly one value:

1. **Hidden** (its `when` value is not in `in`): its `fallback`.
2. **Shown and answered**: the answer. For an `enum` question the answer must be one of `options`.
3. **Shown, unanswered, with a `default`**: the default.
4. **Shown, unanswered, no default**: an error (`QUESTION_UNANSWERED`).

A condition on another question reads that question's resolved value, so a question conditioned on a hidden one sees its fallback. If inference hides every question, every question takes its fallback and the template is written with no question asked.

Some rules involve more than one question, so the schema alone cannot check them. They are checked in code (`scripts/template/questions.js`):
- a `default` or `fallback` that is not one of the question's `options`;
- a condition naming a question that is not declared;
- two questions with the same id;
- a condition cycle.

### No absolute paths

A template never asks for, requires or contains an absolute path. The validator (rule `absolute-path`) fails a template when a `Host` question's `hostKey` names a folder or file, or when a `fixture.json` answer or a question `default` is a drive-letter, UNC or POSIX-rooted path. It names the template and the question. Files under `files/` are not scanned. The host setup skill chooses and checks the tool root when it installs, so the template carries no path.

## Derived values

Sometimes one answer should set several fields. `derived` names values computed from an `enum` answer through a map covering each of its options. A derived value is used as a `[[id]]` substitution point exactly like an answer:

```json
"derived": {
  "reviewMode": { "from": "processLevel", "map": { "prototype": "solo", "mvp": "team", "production": "enterprise" } }
}
```

| Field | Meaning |
|---|---|
| `from` | Id of the `enum` question the value follows |
| `map` | The value for each of that question's options |

Checked in code: `from` must name a declared `enum` question; `map` must cover exactly its options, with no gaps and no extra keys; and a derived id must not reuse a question id. The validator renders `framework-config.json` once per option of every question that feeds it, directly or through a derived value. So every mapped value is checked against the framework schema.

## Setup declaration

Every template declares how much of a project's setup it completes, so a user is never left to work out what is missing. Rendering writes the declaration into the project as `SETUP.md`. A template may not ship its own `SETUP.md`, because that would shadow the declaration.

| Field | Meaning |
|---|---|
| `completes` | Setup the template finishes |
| `leavesToUser` | Setup the user still has to do. An empty list is written as "Nothing is left for you to set up", never left out |
| `host` | Present when the template selects a host setup skill (below) |

`host`:

| Field | Meaning |
|---|---|
| `skill` | The host setup skill |
| `automates` | Host steps the skill performs |
| `leavesToUser` | Host steps the user performs |
| `verified` | Operating systems the skill is verified on |
| `untested` | Operating systems the skill declares but has not been verified on |

At least one of `verified` and `untested` must be non-empty. An OS listed in both is rejected.

## Skill selection

A template selects skills, including host setup skills, in two files under `files/`:

- `framework-config.json`: `projectSkills` lists the skills the project uses.
- `skills-lock.json`: pins each of them to a version in a release of the skill catalog (`rubrical-works/idpf-praxis-skills`):

```json
{
  "catalog": "rubrical-works/idpf-praxis-skills",
  "catalogVersion": "0.23.2",
  "skills": { "react-native-android-setup": "1.0.0", "install-node": "2.0.0" }
}
```

A host setup skill named in `setup.host.skill` must also appear in `projectSkills`. Validation (`scripts/validators/skill-lock.js`) reads the catalog from a **vendored snapshot**, `schemas/skill-catalog/<catalogVersion>/SKILLS-manifest.json`, whose upstream release and SHA-256 are recorded beside it. It never fetches the catalog. Validation fails, naming the skill, when:
- a `projectSkills` entry is not locked;
- a locked skill is not in the catalog;
- a locked skill's version differs from the catalog's;
- the lock names a catalog release with no vendored snapshot.

## Base proposal

A template may ship **at most one** proposal: intent for the project's first work, never application code and never a seed backlog. It is written to `Proposal/` **as a file only**. Creating a project files no tracking issue and adds nothing to a project board; the user runs `/proposal` workflows from the file when they choose.

| Field | Meaning |
|---|---|
| `level` | `none`, `hello-world` (proves the toolchain end to end), `partial` or `fully-realized` |
| `file` | The proposal's path under `files/`, inside `Proposal/` (for example `Proposal/Hello-World.md`). Required unless `level` is `none`; forbidden at `none` |
| `declinable` | The user may decline the proposal when creating the project. Must be `true` at `hello-world`. Handling the decline is Praxis Hub Manager's (`rubrical-worker/px-manager#1405`) |

The package must ship exactly the declared file under `files/Proposal/`, and nothing there at level `none`; anything else is `TEMPLATE_INVALID`. The level always appears in the template's TCAT entry as `baseProposalLevel`, including `none`. The proposal uses the same `[[questionId]]` substitution and answer checks as the charter.

## Substitution

Files the template writes into a project carry **substitution points** where answers go. A substitution point is a question id in double square brackets: `[[questionId]]`. The template's `CHARTER.md` and any base proposal under `Proposal/` use the same syntax and the same answer checks.

The syntax exists because of `/charter`. It treats any single- or double-braced token, such as `{project-name}` or `{{VISION}}`, as an unfilled placeholder and runs the full interview. Square brackets never match that rule, so a filled charter reads as filled.

Two checks keep written files free of placeholders. Both use the placeholder rule of the framework's charter contract, checked in with its provenance under `schemas/charter-contract/<frameworkVersion>/` and applied by `scripts/lib/charter-contract.js`; they never restate it:

1. **Template sources.** A Markdown file in the template that contains a braced token fails validation. Only Markdown files are checked: they are what `/charter` and proposal workflows read, and code files legitimately contain braces (`{children}` in JSX, for example).
2. **Answers.** Each answer is checked before it is substituted. An answer that contains a braced token, or the `TODO: Fill in` marker, is refused (`ANSWER_HAS_TEMPLATE_TOKEN`). Braces that do not form a token, such as `{1}`, are accepted.

Every substitution point must resolve. A point with no value is refused (`SUBSTITUTION_UNRESOLVED`) rather than left in the written file.

## Answers file

A project created from a template keeps `template-answers.json` at its root, validated by `schemas/answers.schema.json`:

| Field | Meaning |
|---|---|
| `formatVersion` | Version of the answers file format, currently `1` |
| `template` | The template the project was created from: its `id` and the `version` the answers were given to |
| `answers` | Every answer the user gave, keyed by question id. Defaults and fallbacks are not recorded; they are re-derived from the template |
| `host` | Present when the template selects a host setup skill: that skill's answers, keyed by skill name and then by the key the skill reads (each `Host` question's `hostKey`). For example `{"react-native-android-setup": {"toolRoot": "D:/android-tools"}}` |
| `signals` | The inference signal values question conditions read at create time, so a re-run hides the same questions |
| `baseProposal` | Present only when the user declined the template's [base proposal](#base-proposal) at creation: `{"declined": true}`, where `declined` is always `true`. A re-run leaves the proposal file out and never writes it, `--overwrite` included. Allowed only when the template's base proposal is `declinable` (`ANSWERS_DECLINE_NOT_DECLINABLE` otherwise). Absent when the proposal was kept |
| `setupArtifacts` | The setup artifacts written at creation (`.npmrc` and every file under `Project/`, `Construction/` and `Transition/`), keyed by path, each with the SHA-256 hex digest of the content written, line endings normalized to LF. A re-run reads it to leave an edited artifact alone and not recreate a deleted one, and updates the digest of each setup artifact it writes or overwrites (see [Re-running a template](#re-running-a-template)). Absent in an answers file written before it was recorded |

## Re-running a template

A template can be re-run against an existing project from its answers file, with no question asked:

```text
node scripts/rerun.js --project <project dir> --template <template package dir> [--overwrite]
```

1. The answers file must exist (`ANSWERS_FILE_MISSING`), be valid JSON matching `schemas/answers.schema.json` (`ANSWERS_FILE_INVALID`), and name the same template id (`ANSWERS_TEMPLATE_MISMATCH`). A decline it records (`baseProposal.declined`) must be for a base proposal the template declares `declinable` (`ANSWERS_DECLINE_NOT_DECLINABLE`).
2. Every recorded answer is checked against the template's current questions. An answer to a question that no longer exists, or an option that no longer exists, is stale. The re-run lists **every** stale answer and stops before writing anything (`ANSWERS_STALE`). It never drops an answer silently or substitutes a default for it.
3. The template is rendered from the recorded answers and signals, so the same template version produces byte-identical files. Every rendered path is checked against the [path rule](#file-paths) before anything is written; one that breaks it stops the re-run with `TMPL_UNSAFE_PATH`, naming the template id and the path, and nothing is written. A base proposal the answers file records as declined (`baseProposal.declined`) is left out of the rendering: it is never written, **`--overwrite` included**, and never reported as missing.
4. A setup artifact recorded in the answers file's `setupArtifacts` is checked first, and the user's change to it stands, **`--overwrite` included**:
   - deleted since creation: not recreated, and reported under `notRecreated`;
   - edited since creation (its content no longer matches the recorded digest): left unchanged, and reported under `preserved`;
   - unedited: compared like any other file, below.
5. Each rendered file is compared with the project's copy:
   - missing: written;
   - identical: left as it is and reported unchanged;
   - different: reported as a conflict and **left unchanged**. With `--overwrite` it is replaced and reported as overwritten.
6. `framework-config.json` is compared with `processFramework`, `domainSpecialist`, `frameworkVersion` and `frameworkPath` excluded on both sides. Praxis Hub Manager sets these four keys at creation, so they differ from the template by design (see Multi-Writer Precedence, `docs/multi-writer-precedence.md` in the authoring repository). The list is fixed and matched by key name alone:
   - a file differing from the template only in those keys is reported unchanged;
   - a difference in any other key is still a conflict, and the file is left unchanged;
   - with `--overwrite` the template's file is written, but the project's current values for the four keys are kept. A key among the four that the project's file lacks is not written.
7. `.gitignore` is compared with Praxis Hub Manager's blocks removed from the project's copy. At creation Praxis Hub Manager writes the template's `.gitignore` back unchanged and appends the entries it lacks as blocks under two headers, `# Project defaults (managed by Praxis Hub Manager)` and `# IDPF Framework (managed by Praxis Hub Manager)` (see Multi-Writer Precedence). A block is Praxis Hub Manager's when it starts with one of those headers and runs to the next blank line or the end of the file. Blocks are recognized by their headers alone, never by their entries, which vary with the installing hub's version. A line appended directly under the last block, with no blank line before it, therefore cannot be told from Praxis Hub Manager's entries: it is read as part of that block, compared as such and kept by `--overwrite`. Lines of the project's own belong after a blank line, where they are compared:
   - a file that is the rendered template file followed by those blocks is reported unchanged. Blank lines between the template's text and the first block, and a line break added after a template file that lacked a final one, are not differences;
   - any other difference (a template line edited, removed or reordered, or a line appended outside the blocks, before or after them) is still a conflict, and the file is left unchanged;
   - with `--overwrite` the template's `.gitignore` is written and the project's blocks are re-appended after it, so Praxis Hub Manager's entries survive. Lines outside the blocks that differ from the template are replaced. A file with no such block is replaced by the template's file alone.

A re-run never merges a template's output with edits made in the project. The two exceptions are steps 6 and 7: within `framework-config.json`, `processFramework`, `domainSpecialist`, `frameworkVersion` and `frameworkPath` are the only values `--overwrite` keeps from the project's copy, and within `.gitignore` the only lines it keeps are Praxis Hub Manager's blocks. Both are what Praxis Hub Manager wrote at creation, not user edits merged in. Merge-preserving resynthesis of anything else is out of scope in `CHARTER.md`.

## Errors

| Code | Condition | Action |
|---|---|---|
| `QUESTION_UNANSWERED` | A shown question has no answer and no default | Ask the question; nothing is written until it is answered |
| `ANSWER_NOT_AN_OPTION` | An answer to an `enum` question is not one of its options | Reject the answer and ask again |
| `ANSWER_HAS_TEMPLATE_TOKEN` | An answer contains a braced token or `TODO: Fill in`, which `/charter` would read as an unfilled placeholder | Reject the answer and ask again; nothing is written |
| `TEMPLATE_INVALID` | The template's question set has problems the schema cannot catch (see [Resolution](#resolution)) | Stop; the problems are listed; nothing is written |
| `ANSWERS_FILE_MISSING` | A re-run's project has no `template-answers.json` | Stop; nothing is written |
| `ANSWERS_FILE_INVALID` | The answers file is not valid JSON or does not match `schemas/answers.schema.json` | Stop; the file and the schema problems are named; nothing is written |
| `ANSWERS_TEMPLATE_MISMATCH` | The answers file names a different template id | Stop; nothing is written |
| `ANSWERS_DECLINE_NOT_DECLINABLE` | The answers file records the base proposal as declined (`baseProposal.declined`), but the template has no base proposal, or its base proposal is not `declinable` | Stop; the template id and version are reported; nothing is written |
| `ANSWERS_STALE` | One or more recorded answers fit no current question or option | Stop; every stale answer is listed; nothing is written |
| `TMPL_UNSAFE_PATH` | A rendered file path breaks the [path rule](#file-paths): it is absolute, has a drive letter or a backslash, has an empty, `.` or `..` segment, or resolves outside the project root | Stop; the template id and the path are reported; nothing is written |
| `SUBSTITUTION_UNRESOLVED` | A `[[questionId]]` point names a question with no resolved value | Stop; the template is invalid and nothing is written |
