# Authoring notes

Notes for people maintaining this tutorial. Learners can ignore this file.

## Branches

- `main` — welcome page and setup. Every part branch is based on it.
- `part-N` — the starting state of part N, with `README.md` replaced by that part's instructions.
- `part-N-solution` — `part-N` plus the finished work. `part-(N+1)` is branched from `part-N-solution`.
- `part-8-housemate` — branched from `part-8`: the housemate migrates the bedroom to 1.0.1 (°F). Merged in part 8.
- `part-9-housemate` — branched from `part-3-solution`, so the living room is still on 1.0.0, in °C: the housemate
  adds a Tuesday–Friday schedule to that old copy. Merged in part 9.

`part-8-solution` and `part-9-solution` contain merge commits.

If you change an earlier part, re-create the later branches (including the housemate branches) so they still build
on it. Rebuild each solution by following its README with the CLI, so that every output quoted in the README is real.

## Every part README follows the same shape

1. The story — what's happening in the house.
2. New ideas — the concepts, in plain words.
3. Steps — each with **Web app**, **AI assistant (MCP)** and **Command line (CLI)** instructions.
4. Checkpoint — a `validate` (or other command) and the result you should see.
5. What you learned, and how to move on.

Web app instructions are marked `🚧 TODO(web)` until they are written.

## Conventions

- Only YAML and JSON settings files are used, to keep things simple.
- In `omni.yaml` examples and solutions, write each target's `aliases` before its `type`. That is the order
  `omni track` writes, so learners' `git diff part-N-solution` shows only real differences.

## The house

| Room | File | Format | Mistake planted in part 1 (fixed in part 2) |
|------|------|--------|---------------------------------------------|
| Bedroom | `thermostats/bedroom.yaml` | YAML | a time of `25:00` |
| Kitchen | `thermostats/kitchen.yaml` | YAML | a day called `Funday` |
| Living Room | `thermostats/living_room.json` | JSON | a temperature of `200` (meant `20`) |
| Bathroom | `thermostats/bathroom.json` | JSON | none |

Temperatures are only ever 10, 15, 20 or 25 °C. These convert to whole numbers in °F **and back again exactly**;
values such as 16 or 21 come back from a °F round trip as `15.999999999999998` (see findings below).

## Versioning rule

Which part of the version goes up depends on how safely a config can be migrated between the two versions, not on
how big the change feels:

| Bump | Rule | Examples |
|------|------|----------|
| PATCH | Guaranteed migratable forward **and** backward, with nothing lost | `move` (when `additionalProperties` is `false`), `scale` |
| MINOR | Guaranteed migratable forward, but not backward | `add` with a default, `remove`, adding to an `enum` |
| MAJOR | Not guaranteed migratable forward | removing a value from an `enum`, tightening a limit |

This is the central message of part 4. A rename or a unit change would be MAJOR under conventional semver; with an
Omni model they are PATCHes, because the migration preserves what the settings mean across the change.

## The thermostat model, version by version

| Version | Part | Change | Migrator | Bump |
|---------|------|--------|----------|------|
| 1.0.0 | 3 | Base: `name` (one of the four rooms), `schedule` of day → time (`HH:MM`) → temperature, 5–30 °C | — | — |
| 1.0.1 | 4 | Temperatures in °F (limits become 41–86) | `scale` gain 1.8 offset 32, scope `/schedule/#.*/#.*` | patch |

The model deliberately has a single migration, to keep the story simple. Part 4 explains MINOR and MAJOR bumps with
examples in words, but the tutorial never creates one.

How each part uses the versions:

- Part 5: only the living room (an American model) moves to 1.0.1; the other rooms stay on 1.0.0. Previews show an
  exact °F → °C round trip for the living room, and the bedroom in °F.
- Part 6: `house.json` refers to every room with `?at=1.0.0`, so composing it shows the living room in °C. The
  Fahrenheit view uses `?at=1.0.1`.
- Part 7: `backups/living_room.json` holds the living room at 1.0.0. Diffing it with today's file puts the °F
  conversion under schematic changes, and finds the housemate's one semantic change (Sunday 09:00, 68 → 77 °F).
- Part 8: you move Monday's heating to 06:30 at 1.0.0 while the housemate migrates the bedroom to 1.0.1. A plain
  `git merge` conflicts, and keeping your lines gives 20 °F, which `validate` rejects. With Omni as the git merge
  driver the merge succeeds: 1.0.1, `06:30: 68`.
- Part 9: the housemate's °C living room edit (on 1.0.0) merges into your °F living room (1.0.1) via the driver, and
  their temperatures are converted. A plain `git merge` succeeds silently and puts °C values into the °F file;
  `validate` then reports 12 errors.

## Things found while testing with omni 2.1.0

All of the above was run end to end with the CLI. Things that affect how the tutorial is written:

- **Regex scope segments need a `#` prefix.** `/schedule/#.*/#.*` works. `/schedule/.*/.*` (the form
  the MCP `model_guide` text describes) matches nothing and the migration silently does nothing.
- **Floating point in `scale` round trips.** 16 °C → 60.8 °F → 15.999999999999998 °C. Hence the restricted
  temperatures above.
- **`omni track` (CLI) has no option for aliases**; the MCP `track` tool does. CLI and web users add aliases by
  editing `omni.yaml`.
- **`omni generate` (CLI) requires `--out`.**
- **A relative `$schema` path is relative to the config file**, not the package root, including `omni:relative/…`.
- **Migrated YAML output drops the quotes on time keys** (`07:00: 20`). Omni reads them back correctly, but a YAML 1.1
  parser would read `07:00` as a number.
- **`validate` points at line 1 for bad keys** (`Funday`, `25:00`) rather than the line with the mistake. For a bad
  value (`200`) it points at the right line.
- **Schema `description` text is not touched by migrations**, so it must not mention units.
- `compose` sorts keys alphabetically in its output.
- With no schema, `validate` passes every config — used at the end of part 1 as a hook into part 2.
- **A config whose `$schema` names a model without `?schema=` still validates**, even when the model has several
  versions, and it isn't clear which version is used. The tutorial always pins the version.
- **`omni diff` of two schema files** compares them as data. Part 3 uses it to show the generated 1.0.0 schema is
  identical to the original ("No changes" twice), and part 4 uses it to show each version's rule changes.
- **`migrate --out` must be inside the package**; a path outside it is refused.
- **`compose` and `migrate` without `--out` overwrite the source file** on the CLI. The READMEs always give `--out`
  for `compose`.
- **Migrated JSON has no newline at the end of the file.**
- **`omni merge` works as a git merge driver** (`omni merge --base %O --local %A --remote %B --out %A`), including
  on git's extensionless temporary files, for both YAML and JSON, and across versions: the result takes the local
  file's version.
- **When `omni merge` can't resolve a clash** (both sides change the same value), it says only
  `Failed to automatically resolve merge conflicts`, with no detail of which setting clashed, and exits 1. As a merge
  driver it leaves the local version in the file, with no conflict markers; git still marks the file as conflicted.
- **`diff` marks a whole added section with `^`**, and the surrounding context lines can be confusing (part 9).
- `merge` sorts keys alphabetically, so the days of the week end up in alphabetical order.
