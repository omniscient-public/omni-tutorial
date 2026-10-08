# Part 9 — Winter is coming

> New here? Start with the welcome page on the `main` branch to get set up.

## The story

The nights are drawing in, and the house is getting ready for winter:

- Your housemate has been planning a **winter schedule for the living room**, with the heating on every weekday
  evening, not just Mondays. But they did it on their laptop, using an **old copy** of the house's settings from
  before the living room's firmware update: version 1.0.0, in **Celsius**. Your living room is on 1.0.1, in
  Fahrenheit. Their work is on the `part-9-housemate` branch.
- Your American cousin is coming for Christmas, and would like to see the **winter heating in Fahrenheit**.

This last part puts together everything you've learned. Each task says what to do and which part covered it, with
a hint. Try it yourself first; if you get stuck, open **Show me how**.

## Tasks

### 1. Check that Omni is your merge driver

You'll need Omni to merge the living room. The `.gitattributes` line from part 8 is already in the repository, but
the `git config` settings belong to your copy only.

*Covered in: part 8, step 5.*

<details>
<summary>Show me how</summary>

Check whether the merge driver is set up:

```bash
git config --get merge.omni.driver
```

If that prints nothing, set it up again:

```bash
git config merge.omni.name "Omni semantic merge"
git config merge.omni.driver "omni merge --base %O --local %A --remote %B --out %A"
```

</details>

### 2. Bring in the winter living room

Merge your housemate's `part-9-housemate` branch. Their living room is on version 1.0.0, in Celsius; yours is on
1.0.1, in Fahrenheit.

*Covered in: part 8.*

> **Hint:** it's one `git merge` command. If Omni is your merge driver, there's nothing else to do.

<details>
<summary>Show me how</summary>

```bash
git merge part-9-housemate --no-edit
```

**AI assistant:**

> Merge the `part-9-housemate` branch into this one with git.

You should see:

```text
Auto-merging thermostats/living_room.json
Merge made by the 'ort' strategy.
```

</details>

Open `thermostats/living_room.json`. It's still on version 1.0.1, in Fahrenheit, and it now has schedules for
Tuesday to Friday as well, at 59 °F and 68 °F. Your housemate wrote them as 15 °C and 20 °C, for version 1.0.0, and
Omni converted them on the way in. Your housemate's Sunday tweak from part 7 (77 °F) is still there too.

> Omni lists the days in alphabetical order (Friday, Monday, Sunday, ...). The order doesn't change what the
> settings mean.

Without Omni, this merge would have gone quietly wrong. Your housemate only *added* lines, so git would have merged
them without complaint, putting their Celsius temperatures into your Fahrenheit file: a living room heated to 15 °F
and 20 °F, well below freezing. Only validation would have caught it.

### 3. Check everything follows the rules

*Covered in: part 2.*

<details>
<summary>Show me how</summary>

```bash
omni validate
```

**AI assistant:**

> Validate the whole Omni package.

You should see **6 passed**.

</details>

### 4. What's changed since autumn?

Your house view from part 7, `generated/house.json`, shows the house before winter. Compose a new house view to
`generated/house-winter.json`, then compare the two, showing only changes in meaning.

*Covered in: parts 6 and 7.*

<details>
<summary>Show me how</summary>

```bash
omni compose house.json --out generated/house-winter.json
omni diff --no-schematic generated/house.json generated/house-winter.json
```

**AI assistant:**

> Compose `house.json` to `generated/house-winter.json`. Then use Omni to compare `generated/house.json` with
> `generated/house-winter.json`, and just show me what changed in meaning.

</details>

You should find two changes in meaning:

- **Living Room:** Tuesday to Friday have been added (Omni marks whole new sections with `^`). That's your
  housemate's winter schedule.
- **Bedroom:** Monday's heating comes on at 06:30 instead of 07:00. That's your change from part 8.

Look at the temperatures: the house view shows them in Celsius, even though the bedroom and living room files are
both in Fahrenheit. The house view asks for every room at version 1.0.0, so Omni converts them on the way in.

### 5. A winter view for your cousin

Make a copy of the winter house view in Fahrenheit, as YAML, at `generated/house-winter-fahrenheit.yaml`. When
you're done, make sure `house.json` still asks for every room at version 1.0.0.

*Covered in: part 6, steps 4 and 5.*

> **Hint:** which version of the thermostat is in Fahrenheit?

<details>
<summary>Show me how</summary>

Change every `?at=1.0.0` in `house.json` to `?at=1.0.1`, then:

```bash
omni compose house.json --out generated/house-winter-fahrenheit.yaml
```

Then change `house.json` back to `?at=1.0.0`.

**AI assistant:**

> Compose `house.json` with every room at version 1.0.1, as YAML, and save it to
> `generated/house-winter-fahrenheit.yaml`. Leave `house.json` as it is.

</details>

The bedroom's Monday should read `06:30: 68`.

## Checkpoint

Validate the package one last time: **6 passed**. Then save your work:

```bash
git add -A
git commit -m "Ready for winter"
```

Compare with the solution if you like: `git diff part-9-solution`.

## What you've learned

Congratulations, you've finished the tutorial! Here's everything you used along the way:

| Idea | What it's for | Part |
|------|---------------|------|
| **Package** and **catalog** | Telling Omni which files to look after | 1 |
| **Schema** and **validation** | Describing what a correct file looks like, and catching mistakes | 2 |
| **Model** and **versions** | Rules that can change over time, with every version on record | 3 |
| **Migrations** | Recording each change to the rules, and how to carry files across it | 4 |
| **Versioning by migratability** | PATCH, MINOR or MAJOR, depending on whether files can move forward and back | 4 |
| **Migrating** | Moving files between versions, forwards or back | 5 |
| **References** and **composing** | Building one consistent view from many files, in any version, units or format | 6 |
| **Semantic diff** | Seeing what really changed, separate from how it's written | 7 |
| **Semantic merge** | Combining people's changes, even across versions | 8, 9 |

The big idea running through all of it: because a model records exactly how its rules change, Omni can move
settings between versions **without changing what they mean**. Changing the units of every setting doesn't have to
break anything, and files on different versions can still be compared, combined and merged.

## Where next?

- Run `omni example` in an empty folder to get Omni's own example package to explore.
- Try Omni on your own settings files: `omni init`, then `omni track` them.
- Find out more at [omni-clm.com](https://omni-clm.com/).
