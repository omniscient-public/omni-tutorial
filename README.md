# Part 6 — One view of the whole house

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

You'd like to see the heating for the whole house in one place: every room's schedule, side by side. But your
thermostats are spread across four files, in two formats, on two different versions, and one of them works in
Fahrenheit.

In this part you'll create a single **house** file that refers to each room's thermostat, and ask Omni to build the
full picture from it, with every room on the same version so they can be compared.

## New ideas

- **Reference** — a setting whose value points at another tracked file, such as `omni:local/bedroom`, instead of
  containing the settings itself. You've already used one: every thermostat's `$schema` line refers to the model.
- **Composing** — building a complete file by replacing every reference with the contents of the file it points at.
  The original files aren't changed.
- **`?at=<version>`** — added to a reference, it means "give me that file, migrated to this version". Compare it with
  `?schema=<version>` from part 3:
  - `?schema=1.0.0` in a thermostat's `$schema` line says "*this* file follows the rules of version 1.0.0".
  - `?at=1.0.0` in a reference says "give me *that* file, as it would look at version 1.0.0".

## Steps

### 1. Create the house file

Create a new file at the top of the repository, `house.json`, that refers to each room by its alias:

```json
{
  "bedroom": "omni:local/bedroom",
  "kitchen": "omni:local/kitchen",
  "living_room": "omni:local/living_room",
  "bathroom": "omni:local/bathroom"
}
```

Then track it.

**Web app**

> 🚧 TODO(web): track `house.json`.

**AI assistant**

> Track `house.json` in Omni.

**Command line**

```bash
omni track house.json
```

### 2. Compose the house

Ask Omni to compose the house file, saving the result to `generated/house.json`.

**Web app**

> 🚧 TODO(web): compose `house.json`, saving the result to `generated/house.json`.

**AI assistant**

> Compose `house.json` and save the result to `generated/house.json`.

**Command line**

```bash
omni compose house.json --out generated/house.json
```

> Always give `compose` an `--out` on the command line. Without one, it replaces `house.json` itself with the
> composed result.

Open `generated/house.json`. Each reference has been replaced by that room's settings, so the whole house is in
one file. But look at Monday in each room:

| Room | Monday |
|------|--------|
| Bathroom | 06:30 → **25**, 08:00 → **15** |
| Bedroom | 07:00 → **20**, 22:00 → **15** |
| Kitchen | 06:30 → **20**, 09:00 → **15**, ... |
| Living Room | 07:00 → **59**, 18:00 → **68**, 23:00 → **59** |

Is the living room really that much warmer? No: its file is on version 1.0.1, so its temperatures are in
Fahrenheit, while the other rooms are in Celsius. Composing has copied each room exactly as it is, so the numbers
can't be compared.

### 3. Put every room on the same version

Add `?at=1.0.0` to each reference in `house.json`:

```json
{
  "bedroom": "omni:local/bedroom?at=1.0.0",
  "kitchen": "omni:local/kitchen?at=1.0.0",
  "living_room": "omni:local/living_room?at=1.0.0",
  "bathroom": "omni:local/bathroom?at=1.0.0"
}
```

**AI assistant** — or ask:

> In `house.json`, make every reference give the room at version 1.0.0.

Compose the house again, as in step 2. This time the living room reads 07:00 → **15**, 18:00 → **20**: Omni
migrated it from 1.0.1 back to 1.0.0 on the way in, converting Fahrenheit to Celsius. Every room is now in Celsius,
and the whole house can be compared at a glance.

Open `thermostats/living_room.json`. It's still in Fahrenheit, because composing never changes the files it reads
from. The American thermostat keeps the settings it understands, and you get a view of the house in the units you
understand.

### 4. The same house, in YAML

Composing can also write the result in a different format. Compose the house again, this time to
`generated/house.yaml`.

**Web app**

> 🚧 TODO(web): compose `house.json` as YAML, saving the result to `generated/house.yaml`.

**AI assistant**

> Compose `house.json` as YAML and save the result to `generated/house.yaml`.

**Command line** — Omni picks the format from the file extension of `--out`:

```bash
omni compose house.json --out generated/house.yaml
```

Same house, same settings, written as YAML. The rooms came from a mixture of YAML and JSON files; how they were
written makes no difference to what they mean.

### 5. A view for an American visitor

Your American cousin is coming to stay and would like to see the heating in Fahrenheit. Change every `?at=1.0.0` in
`house.json` to `?at=1.0.1` and compose to `generated/house-fahrenheit.json`:

```bash
omni compose house.json --out generated/house-fahrenheit.json
```

(Or ask your assistant: *"Compose `house.json` with every room at version 1.0.1, and save it to
`generated/house-fahrenheit.json`."*)

Every room is now in Fahrenheit: 20 °C is 68 °F, and 25 °C is 77 °F. This time the bedroom, kitchen and bathroom
were migrated forward, and the living room was already there.

When you're done, **change `house.json` back to `?at=1.0.0`**.

## Checkpoint

Validate the package. You should see **6 passed**: the model, the four thermostats and the house.

Your `generated` folder should contain `house.json`, `house.yaml` and `house-fahrenheit.json`, and `house.json`
should refer to every room at `?at=1.0.0`.

## What you learned

- A **reference** like `omni:local/bedroom` points at another tracked file.
- **Composing** replaces every reference with the contents of the file it points at, building one complete file.
  It never changes the original files.
- **`?at=<version>`** migrates a referenced file to that version as it's composed, so files on different versions,
  or in different units, come out consistent.
- Composing can write the result as **YAML or JSON**, whatever the originals were written in.

## Next

Save your work, then move on to part 7:

```bash
git add -A
git commit -m "Finish part 6"
git switch part-7
```

Not sure you got it right? Compare with the solution: `git diff part-6-solution`.
