# Part 3 — Describing a thermostat properly

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

All four thermostats now follow the rules, and Omni catches mistakes. But a letter has arrived from the thermostat
manufacturer: **firmware updates are coming**. Each update will change what a thermostat's settings file looks
like.

A schema can only describe one set of rules. Once updates start, some thermostats will be on the old rules and some
on the new, and we'll need to know which is which, and how to get from one to the other.

So before the updates arrive, you'll turn the schema into a **model**: the thermostat's rules, plus a version
number, plus (from part 4) a history of every change.

## New ideas

- **Model** — the rules for a kind of settings file, *and* how those rules change from version to version. A model
  is made of:
  - a **base schema** — the rules as they were at the start (the schema you already have),
  - a **base version** — the version number of those starting rules, and
  - a list of **migrations** — the changes made since. It's empty for now; you'll fill it in part 4.
- **Version** — a number like `1.0.0` that identifies one set of rules. Every settings file says which version of
  the model it follows.
- **Generating a schema** — asking the model for the plain rules of a particular version.

## Steps

### 1. Create the model

Create a new file, `models/thermostat.model.json`, with this content:

```json
{
  "$schema": "https://schemas.omni-clm.com/model/v1/schema",
  "name": "Thermostat",
  "description": "The settings for one room's thermostat.",
  "baseVersion": "1.0.0",
  "baseSchema": PASTE THE SCHEMA HERE,
  "migrations": []
}
```

Then replace `PASTE THE SCHEMA HERE` with the whole of `schemas/thermostat.schema.json`, from its opening `{` to its
closing `}`.

- The first `$schema` line tells Omni this file is a model.
- `baseVersion` says the rules in `baseSchema` are version `1.0.0`.
- `migrations` is empty: nothing has changed yet.

**AI assistant** — or ask:

> Turn `schemas/thermostat.schema.json` into an Omni model at `models/thermostat.model.json`, named Thermostat,
> with base version 1.0.0 and no migrations.

### 2. Track the model, with a nickname

Track the model alongside the schema, and give it the alias `thermostat_model`. For now the old schema stays
exactly where it is, and the thermostats keep using it through its own alias, `thermostat_schema`.

**Web app**

> 🚧 TODO(web): track `models/thermostat.model.json` and give it the alias `thermostat_model`.

**AI assistant**

> Track `models/thermostat.model.json` in Omni with the alias `thermostat_model`.

**Command line**

```bash
omni track models/thermostat.model.json
```

Then add the alias by editing `omni.yaml`, as you did for the schema in part 2:

```yaml
  models/thermostat.model.json:
    aliases:
      - thermostat_model
    type: model
```

Run `omni list` (or ask your assistant to list the package). Omni recognises the new file as a **model**, so there's
now a **Models** section as well as **Configs** and **Schemas**.

### 3. Check that the model's rules are the same as the schema's

Before switching anything over, make sure that version 1.0.0 of the model really is the same set of rules as the
schema you've been using. A model can produce the plain schema for any of its versions, so first ask it for
version 1.0.0.

**Web app**

> 🚧 TODO(web): generate the schema for version 1.0.0 of `models/thermostat.model.json`, saving it to
> `generated/thermostat-1.0.0.schema.json`.

**AI assistant**

> Generate the schema for version 1.0.0 of `models/thermostat.model.json` and save it to
> `generated/thermostat-1.0.0.schema.json`.

**Command line**

```bash
omni generate models/thermostat.model.json --schema 1.0.0 --out generated/thermostat-1.0.0.schema.json
```

Now compare the generated schema with the original. Omni's `diff` compares what two files *mean* rather than just
their text. You'll learn more about it in part 7.

**Web app**

> 🚧 TODO(web): compare `schemas/thermostat.schema.json` with `generated/thermostat-1.0.0.schema.json`.

**AI assistant**

> Use Omni to compare `schemas/thermostat.schema.json` with `generated/thermostat-1.0.0.schema.json`.

**Command line**

```bash
omni diff schemas/thermostat.schema.json generated/thermostat-1.0.0.schema.json
```

You should see:

```text
schematic changes
No changes

semantic changes
No changes
```

The two are identical. Switching the thermostats over to the model won't change their rules at all.

### 4. Switch the thermostats over to the model

The thermostats point at `omni:local/thermostat_schema`. To switch them over, point them at the model's alias,
`thermostat_model`, instead.

A model can have many versions, so a thermostat also has to say which version it follows. Add `?schema=1.0.0` to the
end. In each of the four thermostat files, change the `$schema` line to:

```yaml
$schema: omni:local/thermostat_model?schema=1.0.0
```

```json
  "$schema": "omni:local/thermostat_model?schema=1.0.0",
```

Read it as: "follow the rules of version 1.0.0 of the file nicknamed `thermostat_model`".

**AI assistant** — or ask:

> Make every thermostat file follow version 1.0.0 of the `thermostat_model` model instead of the
> `thermostat_schema` schema.

Validate the package. You should see **6 passed**, with every thermostat now checked against the model:

```text
✓ thermostats/bedroom.yaml  (schema: models/thermostat.model.json?schema=1.0.0)
```

Try a version that doesn't exist, such as `?schema=1.2.0`, and validate. Omni tells you which versions there are:

```text
Target version not present: 1.2.0, available versions: 1.0.0
```

Put it back to `1.0.0`.

### 5. Retire the old schema

Nothing uses the old schema any more, and the model holds the same rules. Stop tracking it and delete it.

**Web app**

> 🚧 TODO(web): untrack and delete `schemas/thermostat.schema.json`.

**AI assistant**

> Untrack `schemas/thermostat.schema.json` in Omni and delete it.

**Command line**

```bash
omni untrack schemas/thermostat.schema.json
git rm schemas/thermostat.schema.json
```

## Checkpoint

Validate the whole package. You should see **5 passed**: the model and the four thermostats, each one checked
against version 1.0.0:

```text
✓ models/thermostat.model.json
✓ thermostats/bathroom.json      (schema: models/thermostat.model.json?schema=1.0.0)
✓ thermostats/bedroom.yaml       (schema: models/thermostat.model.json?schema=1.0.0)
✓ thermostats/kitchen.yaml       (schema: models/thermostat.model.json?schema=1.0.0)
✓ thermostats/living_room.json   (schema: models/thermostat.model.json?schema=1.0.0)
```

## What you learned

- A **model** is a base schema, a base version and a list of migrations: the rules, and how they change.
- Settings files say which **version** of a model they follow, with `?schema=<version>`.
- Omni can **generate** the plain schema for any version of a model, and **diff** can confirm that two sets of
  rules are the same.
- Switching to the model changed nothing about the rules. You checked that before switching, and switched before
  deleting anything. The thermostats follow exactly the same rules as before, but now those rules have a version
  number, ready for the updates to come.

## Next

Save your work, then move on to part 4:

```bash
git add -A
git commit -m "Finish part 3"
git switch part-4
```

Not sure you got it right? Compare with the solution: `git diff part-3-solution`.
