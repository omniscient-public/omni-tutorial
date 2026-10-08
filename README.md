# Part 5 — Updating a device

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

The firmware update from part 4 has arrived. You'd rather keep Celsius, so the bedroom, kitchen and bathroom
thermostats stay on version 1.0.0. But the living room thermostat turns out to be the American model, and it
installs updates by itself: it's now running version 1.0.1, in Fahrenheit.

Its settings file needs to catch up. In this part you'll update it, then try moving files between the two versions
in both directions.

## New ideas

- **Migrating** a settings file — moving it from one version of its model to another, by running the model's
  migrations on it. Omni can migrate forward to a newer version or back to an older one.
- **Previewing** a migration — seeing what a file would look like at another version, without changing the file.

## Steps

### 1. Update the living room

Migrate the living room to version 1.0.1.

**Web app**

> 🚧 TODO(web): migrate `thermostats/living_room.json` to version 1.0.1.

**AI assistant**

> Migrate `thermostats/living_room.json` to version 1.0.1, saving it in place.

**Command line**

```bash
omni migrate thermostats/living_room.json --at 1.0.1
```

Omni reports where the file came from and where it went:

```text
✓ thermostats/living_room.json [1.0.0] → thermostats/living_room.json [1.0.1]
```

Open `thermostats/living_room.json`. The `$schema` line now says `1.0.1`, and every temperature has been converted
to Fahrenheit: 15 °C has become 59 °F, and 20 °C has become 68 °F. The times haven't changed:

```json
{
  "$schema": "omni:local/thermostat_model?schema=1.0.1",
  "name": "Living Room",
  "schedule": {
    "Monday": {
      "07:00": 59,
      "18:00": 68,
      "23:00": 59
    },
    ...
```

Validate the package. You should see **5 passed**. The thermostats are now on different versions, and that's fine:
each one is checked against the version it says it follows.

### 2. Going back, with nothing lost

The switch to Fahrenheit was a PATCH, so the living room should be able to go back to Celsius exactly. Preview it at
1.0.0, without changing the file.

**Web app**

> 🚧 TODO(web): preview `thermostats/living_room.json` at version 1.0.0.

**AI assistant**

> Show me what `thermostats/living_room.json` would look like at version 1.0.0, without changing it.

**Command line** — save the preview to a separate file, in a `previews` folder:

```bash
omni migrate thermostats/living_room.json --at 1.0.0 --out previews/living_room.json
```

The preview has exactly the temperatures the living room started with: 15 and 20. Celsius to Fahrenheit and back
again, with nothing lost.

### 3. What would the bedroom look like?

Now preview a thermostat going the other way: the bedroom, at version 1.0.1.

**Web app**

> 🚧 TODO(web): preview `thermostats/bedroom.yaml` at version 1.0.1.

**AI assistant**

> Show me what `thermostats/bedroom.yaml` would look like at version 1.0.1, without changing it.

**Command line**

```bash
omni migrate thermostats/bedroom.yaml --at 1.0.1 --out previews/bedroom.yaml
```

```yaml
$schema: omni:local/thermostat_model?schema=1.0.1
name: Bedroom
schedule:
  Monday:
    07:00: 68
    22:00: 59
  ...
```

The bedroom's 20 °C is 68 °F, and its 15 °C is 59 °F. Your real bedroom file is still on 1.0.0, in Celsius.

> Omni writes times without quotes (`07:00:` rather than `"07:00":`). Omni reads them back the same way; it's just
> a different way of writing the same thing.

### 4. Tidy up

You don't need the previews any more. Delete the `previews` folder.

## Checkpoint

Validate the package. You should see **5 passed**.

Your thermostats are now on:

| Thermostat | Version |
|------------|---------|
| Bedroom | 1.0.0, in Celsius |
| Kitchen | 1.0.0, in Celsius |
| Bathroom | 1.0.0, in Celsius |
| Living Room | 1.0.1, in Fahrenheit |

## What you learned

- **Migrating** moves a settings file between versions of its model, forward or back, by running the model's
  migrations.
- You can **preview** a migration without changing the original file.
- Files on different versions of the same model can sit side by side, each checked against its own version.
- A PATCH version can be crossed in either direction with nothing lost.

## Next

The thermostats are now on different versions, in different units. In part 6 you'll bring them together into one
consistent view of the whole house.

Save your work, then move on to part 6:

```bash
git add -A
git commit -m "Finish part 5"
git switch part-6
```

Not sure you got it right? Compare with the solution: `git diff part-5-solution`.
