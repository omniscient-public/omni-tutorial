# Part 1 — What have we got?

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

It's moving-in day. Every room has a smart thermostat, and each one has a settings file saying when the heating
changes and what temperature it changes to. The files are in the `thermostats` folder:

| Room | File |
|------|------|
| Bedroom | `thermostats/bedroom.yaml` |
| Kitchen | `thermostats/kitchen.yaml` |
| Living Room | `thermostats/living_room.json` |
| Bathroom | `thermostats/bathroom.json` |

Open a couple of them. They all say the same kind of thing — a room name, then for each day a list of times and
temperatures (°C) — but they come from different brands, so they're written in two different formats: YAML and
JSON. (To keep things short, each file only has a couple of days filled in.)

Right now they're just loose files. In this part you'll tell Omni about them.

## New ideas

- **Package** — a folder that Omni looks after. You turn a folder into a package once, and Omni then works with
  everything inside it.
- **Catalog** — the list of files a package looks after. It lives in a file called `omni.yaml` at the top of the
  package.
- **Tracking** — adding a file to the catalog. Omni only works with files it is tracking.
- **Config** — short for configuration: a settings file, like our thermostat files. (Later we'll meet other kinds of
  file Omni can track.)
- **Alias** — a nickname for a tracked file, such as `bedroom` instead of `thermostats/bedroom.yaml`. You'll use these
  from part 3 onwards.

## Steps

### 1. Turn the folder into a package

**Web app**

> 🚧 TODO(web): initialise a package at the top of the repository.

**AI assistant**

> Make this folder an Omni package.

**Command line** — from the top of the repository:

```bash
omni init
```

A new file, `omni.yaml`, appears. Open it — the catalog is empty for now:

```yaml
catalogVersion: 1
```

### 2. Track the four thermostats

**Web app**

> 🚧 TODO(web): track each file in `thermostats`.

**AI assistant**

> Track the four thermostat files in the `thermostats` folder.

**Command line**

```bash
omni track thermostats/bedroom.yaml
omni track thermostats/kitchen.yaml
omni track thermostats/living_room.json
omni track thermostats/bathroom.json
```

Open `omni.yaml` again. Each file is now listed, and Omni has worked out that each one is a `config`.

### 3. See what Omni is tracking

**Web app**

> 🚧 TODO(web): view the package's tracked files.

**AI assistant**

> List the files this Omni package is tracking.

**Command line**

```bash
omni list
```

You should see all four thermostats listed under **Configs**.

### 4. Give each thermostat a nickname

Typing `thermostats/living_room.json` gets tiresome. Give each file an alias, the name of its room.

**AI assistant**

> In the Omni catalog, give each thermostat an alias that is its file name without the extension — for example
> `bedroom`.

**Web app and command line** — edit `omni.yaml` so it looks like this:

```yaml
catalogVersion: 1
targets:
  thermostats/bathroom.json:
    aliases:
      - bathroom
    type: config
  thermostats/bedroom.yaml:
    aliases:
      - bedroom
    type: config
  thermostats/kitchen.yaml:
    aliases:
      - kitchen
    type: config
  thermostats/living_room.json:
    aliases:
      - living_room
    type: config
```

## Checkpoint

Ask Omni to check the whole package.

**Web app**

> 🚧 TODO(web): validate the package.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

You should see **4 passed**.

Everything passed… but take a closer look at `thermostats/kitchen.yaml`. Which day is "Funday"? And what time is
`25:00` in the bedroom? Omni said these files were fine because it hasn't been told what a *correct* thermostat
file looks like. That's what part 2 is about.

## What you learned

- A **package** is a folder Omni looks after; `omni init` creates one.
- The **catalog** (`omni.yaml`) lists the files Omni is **tracking**.
- Settings files are **configs**, and they can be YAML or JSON — Omni handles both.
- **Aliases** are nicknames for tracked files.
- `validate` can only catch mistakes once Omni knows the rules.

## Next

Save your work, then move on to part 2:

```bash
git add -A
git commit -m "Finish part 1"
git switch part-2
```

Not sure you got it right? Compare with the solution: `git diff part-1-solution`.
