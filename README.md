# Part 8 — Two people, one thermostat

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

You and your housemate have both been busy with the bedroom thermostat:

- **You** want the heating on earlier on Monday mornings: 06:30 instead of 07:00.
- **Your housemate** has installed the latest firmware on the bedroom thermostat, version 1.0.1, so its settings
  file is now in **Fahrenheit**, like the living room's.

You each made your change on your own copy of the settings. Your housemate's update is waiting on the
`part-8-housemate` branch. Now the two have to be brought together.

## New ideas

- **Branch** — a separate line of changes to the same files. You're working on `part-8`; your housemate made their
  change on `part-8-housemate`.
- **Merging** — combining the changes from two branches. A merge looks at three versions of a file:
  - the **base**: the file as it was before either of you changed it,
  - the **local** version: yours, and
  - the **remote** version: the one being merged in, your housemate's.
- **Conflict** — when a merge can't work out how to combine the changes by itself, and asks a person to decide.
- **Semantic merge** — merging by what the settings *mean*, rather than line by line. Omni understands that your
  change and your housemate's are about different things: *when* the heating comes on, and *which units* the file
  uses. And it knows how to translate one version of the file into another, so it can combine them.
- **Merge driver** — a tool that git hands files to when merging them. You'll make Omni the merge driver for the
  thermostat files.

This part uses `git`, the tool that keeps track of the tutorial's branches, as well as Omni. If you're using an AI
assistant, it can run the `git` commands for you.

## Steps

### 1. Make your change

In `thermostats/bedroom.yaml`, change Monday's `"07:00": 20` to `"06:30": 20`:

```yaml
schedule:
  Monday:
    "06:30": 20
    "22:00": 15
```

Save it as a commit on your branch:

```bash
git commit -am "Warm the bedroom earlier on Mondays"
```

**AI assistant** — or ask:

> In `thermostats/bedroom.yaml`, change Monday's 07:00 to 06:30, keeping the temperature at 20, and commit it with the
> message "Warm the bedroom earlier on Mondays".

**Web app**

> 🚧 TODO(web): edit and commit the change on the `part-8` branch.

### 2. See your housemate's change

```bash
git show part-8-housemate
```

Your housemate migrated the bedroom to version 1.0.1, just as you did for the living room in part 5. The `$schema`
line now says `1.0.1`, and every temperature has been converted to Fahrenheit: 20 became 68, and 15 became 59.

To git, that's a change to almost every line in the file.

### 3. Try an ordinary merge

Merge your housemate's branch into yours:

```bash
git merge part-8-housemate
```

**AI assistant** — or ask:

> Merge the `part-8-housemate` branch into this one with git.

Git stops with a conflict:

```text
CONFLICT (content): Merge conflict in thermostats/bedroom.yaml
Automatic merge failed; fix conflicts and then commit the result.
```

Open `thermostats/bedroom.yaml`:

```text
$schema: omni:local/thermostat_model?schema=1.0.1
name: Bedroom
schedule:
  Monday:
<<<<<<< HEAD
    "06:30": 20
    "22:00": 15
=======
    07:00: 68
    22:00: 59
>>>>>>> part-8-housemate
  Saturday:
    09:00: 68
    23:00: 59
```

Git merges line by line. Where only your housemate changed a line, it took their version: the `$schema` line and
Saturday. Where you both changed Monday, it has put both versions between markers, `<<<<<<<` to `>>>>>>>`, and
wants you to choose.

### 4. Resolve it by hand, and see what goes wrong

The obvious way to resolve it is to keep your Monday, since your housemate didn't mean to change the times. Edit
Monday to keep just your two lines, deleting the markers and your housemate's lines:

```yaml
  Monday:
    "06:30": 20
    "22:00": 15
```

Now validate the bedroom.

**AI assistant**

> Validate `thermostats/bedroom.yaml` with Omni.

**Command line**

```bash
omni validate thermostats/bedroom.yaml
```

It fails:

```text
FAIL thermostats/bedroom.yaml
MINIMUM must be >= 41
> 5 |     "06:30": 20
```

The file says it's on version 1.0.1, which is in Fahrenheit, but your Monday lines are still in Celsius. You've
just asked for the bedroom to be heated to 20 °F, about −7 °C. Thankfully, the rules from part 2 caught it. To fix it
by hand, you'd have to convert your temperatures yourself, and that's an easy mistake to make, or to miss.

Abandon this merge, putting everything back as it was before step 3:

```bash
git merge --abort
```

### 5. Make Omni the merge driver

Tell git to hand thermostat files to Omni when merging them. It takes two parts.

First, tell git that thermostat files use a merge driver called `omni`, by adding this line to the end of the
`.gitattributes` file at the top of the repository:

```text
thermostats/* merge=omni
```

Commit it:

```bash
git commit -am "Merge thermostat files with Omni"
```

Second, tell git what the `omni` merge driver does:

```bash
git config merge.omni.name "Omni semantic merge"
git config merge.omni.driver "omni merge --base %O --local %A --remote %B --out %A"
```

Git fills in `%O`, `%A` and `%B` with the base, your version and the other version.

**AI assistant** — or ask for all of this at once:

> Make Omni the git merge driver for the files in `thermostats`: add `thermostats/* merge=omni` to `.gitattributes`
> and commit it, then configure the `omni` merge driver to run
> `omni merge --base %O --local %A --remote %B --out %A`.

> The `.gitattributes` line is part of the repository, so it's shared with anyone who clones it. The `git config`
> settings only apply to your copy, so everyone who wants to merge with Omni runs those two commands themselves.

### 6. Merge again

```bash
git merge part-8-housemate --no-edit
```

This time there's no conflict:

```text
Auto-merging thermostats/bedroom.yaml
Merge made by the 'ort' strategy.
```

Open `thermostats/bedroom.yaml`:

```yaml
$schema: omni:local/thermostat_model?schema=1.0.1
name: Bedroom
schedule:
  Monday:
    06:30: 68
    22:00: 59
  Saturday:
    09:00: 68
    23:00: 59
```

Both changes are there. The bedroom is on your housemate's new firmware, in Fahrenheit, **and** the heating comes
on at 06:30 on Mondays. Look at the temperature: `68`. Omni brought your change across the version change,
converting your 20 °C to 68 °F on the way.

That's what makes this a *semantic* merge. Git saw two sets of edited lines. Omni saw two changes in meaning, a new
time and a change of units, and because the thermostat model records exactly how to translate a file between
versions, it could apply your change in your housemate's units.

Validate the package: **6 passed**.

### When Omni can't decide

Sometimes two people really do want different things: you set Monday at 07:00 to 20 °C, and your housemate sets the
same time to 25 °C. No tool can know which of you is right. Omni reports:

```text
Failed to automatically resolve merge conflicts
```

and git marks the file as conflicted, for the two of you to sort out. Omni only merges automatically when the
changes can be combined without anyone losing what they asked for.

## Checkpoint

Validate the package. You should see **6 passed**.

`thermostats/bedroom.yaml` should be on version 1.0.1, with Monday at `06:30: 68` and `22:00: 59`.

## What you learned

- **Merging** combines two sets of changes to the same file, using three versions: the **base**, the **local** and
  the **remote**.
- An ordinary merge works line by line. A change of version rewrites almost every line, so it conflicts with nearly
  any other change, and resolving it by hand means translating between versions yourself.
- **`omni merge`** merges by meaning. It can combine a change to the settings with a change of version, carrying
  your change into the new version, units and all.
- A **merge driver** makes git use Omni automatically for the files you choose.
- When two changes really do clash, Omni leaves the decision to you.

## Next

Your work is already committed. Move on to part 9, the last part:

```bash
git switch part-9
```

Not sure you got it right? Compare with the solution: `git diff part-8-solution`.
