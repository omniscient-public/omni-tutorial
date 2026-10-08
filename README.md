# Part 4 — A firmware update

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

The thermostat manufacturer has been bought by an American company, and it has announced a firmware update,
version **1.0.1**: from now on, thermostats work in **Fahrenheit** instead of Celsius.

Ordinarily, that would be bad news. Changing the units a setting is measured in is what software people call a
**breaking change**: every number in every existing settings file suddenly means something different. A bedroom set
to `20` would go from a comfortable 20 °C to a freezing 20 °F. Every file would have to be fixed by hand, and old and
new files couldn't be mixed.

In this part you'll record the update in the thermostat model as a **migration**, and see that with Omni, it breaks
nothing. Your thermostats don't change yet: they stay on version 1.0.0 until part 5.

## New ideas

- **Migration** — one update to a model: the version it leads `to`, a `description`, and a list of `steps`.
  Migrations are listed oldest first, and each one starts from the version before it.
- **Step** — one change within a migration. A step has:
  - a `functionName`: which kind of change it is (Omni calls these **migrators**),
  - a `scope`: where in the file the change happens,
  - `args`: the details of the change, and
  - a `description`, for people reading the model.
- **A step changes the rules *and* the settings.** Each step describes how to change the rules (the schema) *and*
  how to change a settings file to match. That's what will let Omni update your thermostats in part 5.
- **Meaning is kept.** Because the model records exactly how to translate a file from one version to the next,
  "heat the bedroom to 20 °C at 7:00" in version 1.0.0 and "heat the bedroom to 68 °F at 7:00" in version 1.0.1 are
  the *same setting*, written two ways. Omni can move a file between them, in either direction, without changing
  what it means.
- **Version numbers** have three parts: `MAJOR.MINOR.PATCH`. Usually the MAJOR number goes up for any change that
  would break existing files. In Omni, files don't have to break: they can be moved. So which part goes up depends
  on one question: *can a thermostat file always be moved to the new version, and back again?*

  | Bump | When | Example |
  |------|------|---------|
  | **PATCH** (`1.0.0` → `1.0.1`) | Every file can always move forward **and** back, with nothing lost. | renaming a setting |
  | **MINOR** (`1.0.0` → `1.1.0`) | Every file can always move forward, but moving back might lose something. | adding a new setting with a default value: going back would lose it |
  | **MAJOR** (`1.0.0` → `2.0.0`) | Some files might not be able to move forward at all. | removing a room from the allowed list: that room's thermostat can't follow the new rules |

  This isn't about how *big* a change feels. It's about whether files can move safely between versions.

## Steps

### 1. Add the migration

Add this migration to the `migrations` list in `models/thermostat.model.json`, between the `[` and `]`:

```json
    {
      "to": "1.0.1",
      "description": "Temperatures are now in Fahrenheit instead of Celsius.",
      "steps": [
        {
          "description": "Convert every temperature from Celsius to Fahrenheit.",
          "functionName": "scale",
          "scope": "/schedule/#.*/#.*",
          "args": {
            "gain": 1.8,
            "offset": 32
          }
        }
      ]
    }
```

**AI assistant** — or ask:

> Add a migration to the thermostat model for version 1.0.1 that converts every temperature in `schedule` from
> Celsius to Fahrenheit.

The `scale` migrator converts numbers: it multiplies by `gain`, then adds `offset`. Fahrenheit is Celsius × 1.8 + 32,
so 20 °C becomes 68 °F.

The **scope** says where the temperatures are: three levels down, inside `schedule`, then a day, then a time. Read
it one part at a time:

| Part of the scope | Means |
|-------------------|-------|
| `/schedule` | go into `schedule` |
| `/#.*` | then into **every** day. `#` marks a pattern, and `.*` matches anything |
| `/#.*` | then into **every** time, and convert the temperature there |

So one step converts every temperature on every day.

### 2. See how the rules changed

Generate the schema for version 1.0.1, and compare it with the schema for 1.0.0 that you generated in part 3.

**Web app**

> 🚧 TODO(web): generate the schema for version 1.0.1 of the `thermostat_model` model to
> `generated/thermostat-1.0.1.schema.json`, then compare it with `generated/thermostat-1.0.0.schema.json`.

**AI assistant**

> Generate the schema for version 1.0.1 of the `thermostat_model` model to `generated/thermostat-1.0.1.schema.json`, then
> compare it with `generated/thermostat-1.0.0.schema.json`.

**Command line**

```bash
omni generate omni:local/thermostat_model --schema 1.0.1 --out generated/thermostat-1.0.1.schema.json
omni diff generated/thermostat-1.0.0.schema.json generated/thermostat-1.0.1.schema.json
```

Look closely. You didn't write any new limits, but they've changed:

```text
-          "minimum": 5,
+          "minimum": 41,

-          "maximum": 30,
+          "maximum": 86,
```

The `scale` step converted the **rules** as well as the temperatures: 5–30 °C is 41–86 °F, so a thermostat still
can't be set to freeze or cook a room.

### 3. Which version number?

Every temperature can be converted to Fahrenheit and back again exactly, and the limits are converted too, so a
file that follows the rules before the change still follows them after it, in either direction. Forward and back,
with nothing lost: a **PATCH** bump, `1.0.0` → `1.0.1`.

## What just happened?

| | Usually | In Omni |
|-|---------|---------|
| Switching to Fahrenheit | **MAJOR**: every number in every file changes meaning, and every file breaks | **PATCH**: the migration converts every temperature, and the limits, forward and back |

A change that would normally break every thermostat file has become a safe, reversible update. That's the key idea
of an Omni model: the rules can change shape, but because every migration says how to carry a file across, **what
the settings mean is preserved** from one version to the next.

## Checkpoint

Validate the whole package. You should still see **5 passed**.

The model now has two versions, 1.0.0 and 1.0.1. Your thermostats all still say `?schema=1.0.0`, so they're still
checked against the original rules, and they still pass. Adding a version to a model never breaks the files that
use an older one.

## What you learned

- A **migration** records one update to a model. Its **steps** say what changes, using **migrators** such as
  `scale`.
- A step's **scope** says where it applies, and `#.*` matches every key at that level.
- Every step changes the **rules** and says how to change the **settings** to match. `scale` even converts the
  limits for you.
- A change that would normally **break** every file, such as changing units, becomes a safe, reversible update,
  because the migration carries each file across with its **meaning preserved**.
- **Version numbers** say how safely files can move between versions: PATCH if they can always go forward and
  back with nothing lost, MINOR if they can always go forward, MAJOR if some might not be able to move forward.

## Next

Your thermostats are still on 1.0.0. In part 5 one of them gets the update.

Save your work, then move on to part 5:

```bash
git add -A
git commit -m "Finish part 4"
git switch part-5
```

Not sure you got it right? Compare with the solution: `git diff part-4-solution`.
