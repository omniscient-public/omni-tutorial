# Part 7 — What changed?

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

Two things have happened since part 6.

First, you've found that the living room thermostat saved a backup of its settings before it updated itself in
part 5. The backup is `backups/living_room.json`, still on version 1.0.0, in Celsius.

Second, your housemate mentions they "tweaked something" in the living room heating while you were out. They can't
remember what.

You'd like to know exactly what your housemate changed.

## New ideas

- **Comparing** two settings files (Omni calls it **diff**, short for "difference"). Omni sorts the differences it
  finds into two kinds:
  - **Schematic changes** — differences in *how the settings are written*, because the files are on different
    versions of the model. Here, that's the switch to Fahrenheit.
  - **Semantic changes** — differences in *what the settings mean*: a different temperature, a different time,
    another day added.
- To tell them apart, Omni brings both files to the same version before comparing what they mean, using the
  model's migrations, just as composing did in part 6.

## Steps

### 1. An ordinary comparison

First, see what an ordinary, line-by-line comparison makes of it. This is what you get comparing
`backups/living_room.json` with `thermostats/living_room.json` using a typical text comparison tool, such as
`git diff`. Lines starting `-` are only in the backup; lines starting `+` are only in today's file:

```diff
 {
-  "$schema": "omni:local/thermostat_model?schema=1.0.0",
+  "$schema": "omni:local/thermostat_model?schema=1.0.1",
   "name": "Living Room",
   "schedule": {
     "Monday": {
-      "07:00": 15,
-      "18:00": 20,
-      "23:00": 15
+      "07:00": 59,
+      "18:00": 68,
+      "23:00": 59
     },
     "Sunday": {
-      "09:00": 20,
-      "23:00": 15
+      "09:00": 77,
+      "23:00": 59
     }
   }
 }
```

Every temperature has changed. Somewhere in there is your housemate's tweak, but which one is it? The switch to
Fahrenheit changed every number, and that's all mixed in with whatever your housemate did. You could convert each
one by hand to find out... or ask Omni.

### 2. Compare with Omni

**Web app**

> 🚧 TODO(web): compare `backups/living_room.json` with `thermostats/living_room.json`.

**AI assistant**

> Use Omni to compare `backups/living_room.json` with `thermostats/living_room.json`.

**Command line**

```bash
omni diff backups/living_room.json thermostats/living_room.json
```

Omni's answer comes in two sections.

**Schematic changes** lists the temperatures again, changing from Celsius numbers to Fahrenheit numbers. That's the
update from part 5: it changed how every temperature is *written*.

**Semantic changes** has just one entry:

```text
semantic changes
    "Sunday": {
-      "09:00": 68,
+      "09:00": 77,
      "23:00": 59
```

That's your housemate's tweak: they turned the living room up on Sunday mornings. Omni shows it in the units of
today's file, Fahrenheit: 68 °F to 77 °F, which is 20 °C to 25 °C. Every other difference was the switch to
Fahrenheit, which changed how the settings are written but not what they mean.

### 3. Just the changes in meaning

Usually you only care about what changed in meaning. Ask for just that.

**Web app**

> 🚧 TODO(web): compare `backups/living_room.json` with `thermostats/living_room.json`, showing only semantic
> changes.

**AI assistant**

> Use Omni to compare `backups/living_room.json` with `thermostats/living_room.json`. Just show me what changed in
> meaning.

**Command line** — `--no-schematic` hides the schematic changes:

```bash
omni diff --no-schematic backups/living_room.json thermostats/living_room.json
```

Now there's only the one line that matters: Sunday at 09:00, from 68 to 77.

### 4. What's different in the house view?

Your house view from part 6, `generated/house.json`, was built before your housemate's tweak, so it's out of date.
Compose a fresh one alongside it, then compare the two.

**Web app**

> 🚧 TODO(web): compose `house.json` to `generated/house-latest.json`, then compare `generated/house.json` with
> `generated/house-latest.json`.

**AI assistant**

> Compose `house.json` to `generated/house-latest.json`, then use Omni to compare `generated/house.json` with
> `generated/house-latest.json`.

**Command line**

```bash
omni compose house.json --out generated/house-latest.json
omni diff generated/house.json generated/house-latest.json
```

Both house views have every room at version 1.0.0, so there are no schematic changes. There's one semantic change,
in Celsius this time, because that's what the house view uses:

```text
    "Sunday": {
-        "09:00": 20,
+        "09:00": 25,
```

### 5. Tidy up

Now you know what changed, bring the house view up to date. Compose `house.json` to `generated/house.json` again,
as in part 6, then delete `generated/house-latest.json`.

## Checkpoint

Validate the package. You should still see **6 passed**.

`generated/house.json` should now show the living room at 25 °C at 09:00 on Sunday.

## What you learned

- **Diff** compares two settings files, even when they're on different versions of a model, or in different units.
- **Schematic changes** are differences in how the settings are written, caused by moving between versions.
- **Semantic changes** are differences in what the settings mean.
- An ordinary line-by-line comparison mixes the two together. Omni separates them, so you can find the one real
  change hidden among many rewritten lines.

## Next

Save your work, then move on to part 8:

```bash
git add -A
git commit -m "Finish part 7"
git switch part-8
```

Not sure you got it right? Compare with the solution: `git diff part-7-solution`.
