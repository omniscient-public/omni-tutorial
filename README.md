# Part 2 — Catching mistakes

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

At the end of part 1, Omni said all four thermostat files were fine. They aren't:

- the bedroom changes temperature at `25:00`, a time that doesn't exist,
- the kitchen has a schedule for `Funday`, and
- the living room heats up to `200` °C on Sunday mornings. Someone meant to type `20`.

Omni missed these because nobody had told it what a correct thermostat file looks like. In this part you give it
the rules, and let it find the mistakes for you.

## New ideas

- **Schema** — a file that describes what a correct settings file looks like: which settings it must have, and
  which values are allowed. Omni uses the [JSON Schema](https://json-schema.org/) standard for this.
- **`$schema`** — a line at the top of a settings file saying which schema it should follow.
- **Validation** — checking a file against its schema. A file that follows every rule is **valid**.

## The rules for a thermostat

A schema has been written for you: `schemas/thermostat.schema.json`. You don't need to understand every line of
it, but here's what it says, in plain words:

| Rule | In the schema |
|------|---------------|
| A thermostat file has a `name` and a `schedule`, and nothing else. | `required` and `"additionalProperties": false` |
| The `name` is one of Bedroom, Kitchen, Living Room or Bathroom. | `enum` under `name` |
| The `schedule` is a list of days, and each day is Monday to Sunday. | `propertyNames` under `schedule` |
| Each day lists at least one time. | `minProperties` |
| Times are on the 24-hour clock, `00:00` to `23:59`. | `pattern` |
| Temperatures are numbers from 5 to 30 (°C). | `minimum` and `maximum` |

The rule about temperatures is set to sensible limits for a home: no thermostat should ever let a room freeze or
cook.

## Steps

### 1. Track the schema, with a nickname

Omni needs to track the schema, just like the thermostats. Give it the alias `thermostat_schema` so the thermostat
files can refer to it easily.

**Web app**

> 🚧 TODO(web): track `schemas/thermostat.schema.json` and give it the alias `thermostat_schema`.

**AI assistant**

> Track `schemas/thermostat.schema.json` in Omni with the alias `thermostat_schema`.

**Command line**

```bash
omni track schemas/thermostat.schema.json
```

Then add the alias by editing `omni.yaml`, as you did in part 1:

```yaml
  schemas/thermostat.schema.json:
    aliases:
      - thermostat_schema
    type: schema
```

Run `omni list` (or ask your assistant to list the package). There's now a **Schemas** section as well as
**Configs**.

### 2. Tell each thermostat which rules to follow

Add a `$schema` line to the **top** of each thermostat file. `omni:local/thermostat_schema` means "the file in this
package with the alias `thermostat_schema`". YAML and JSON write it slightly differently:

`thermostats/bedroom.yaml` and `thermostats/kitchen.yaml`:

```yaml
$schema: omni:local/thermostat_schema
name: Bedroom
...
```

`thermostats/living_room.json` and `thermostats/bathroom.json`:

```json
{
  "$schema": "omni:local/thermostat_schema",
  "name": "Bathroom",
  ...
}
```

**AI assistant** — you can ask instead:

> Make every thermostat file in this Omni package follow the schema with the alias `thermostat_schema`.

### 3. Find the mistakes

**Web app**

> 🚧 TODO(web): validate the package.

**AI assistant**

> Validate the whole Omni package and tell me what's wrong.

**Command line**

```bash
omni validate
```

This time you should see **3 failed** and **2 passed**: the schema itself and the bathroom are fine, and the other
three thermostats each have a problem. Omni explains each one:

```text
FAIL thermostats/bedroom.yaml
PROPERTYNAMES property name '25:00' is invalid

FAIL thermostats/kitchen.yaml
PROPERTYNAMES property name 'Funday' is invalid

FAIL thermostats/living_room.json
MAXIMUM must be <= 30
> 11 |       "09:00": 200,
```

> **Tip:** for a bad *value*, such as the `200`, Omni points at the exact line. For a bad *name*, such as `Funday`,
> it currently points at the top of the file, so read the message to see what to look for.

### 4. Fix them

Edit the three files:

- **Bedroom:** change `"25:00"` to `"23:00"`.
- **Kitchen:** change `Funday` to `Sunday`.
- **Living Room:** change `200` to `20`.

Or ask your assistant:

> Fix the validation errors in the thermostat files: the bedroom's 25:00 should be 23:00, the kitchen's Funday
> should be Sunday, and the living room's 200 should be 20.

## Checkpoint

Validate the package again. You should see **5 passed**.

### Try it yourself

Break a rule on purpose and see what Omni says. For example, in `thermostats/bathroom.json`:

- set a temperature to `35`,
- add a schedule for `"Someday"`, or
- add a new setting such as `"colour": "blue"`.

Validate, read the message, then put it back.

## What you learned

- A **schema** describes what a correct settings file looks like.
- Omni can track schemas, and give them **aliases**, just like configs.
- A **`$schema`** line connects a settings file to its rules. `omni:local/<alias>` refers to another file in the
  same package.
- **Validation** finds mistakes and explains them — but only once the rules exist.

## Next

Save your work, then move on to part 3:

```bash
git add -A
git commit -m "Finish part 2"
git switch part-3
```

Not sure you got it right? Compare with the solution: `git diff part-2-solution`.
