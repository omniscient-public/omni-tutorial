# Omni tutorial: the smart thermostat house

Welcome! This hands-on tutorial teaches you **Omni** by using it to look after the heating in a house.

## The story

You've just moved into a house with a smart thermostat in every room. Each thermostat has a small settings file
saying what temperature the room should be at different times of the day.

The thermostats were bought at different times from different brands, so their files don't all look the same: some
are YAML and some are JSON. Some of them contain mistakes. Over the course of the tutorial the manufacturer
releases firmware updates that change what the files must look like, and other people in the house start changing
the settings too.

Omni helps you keep all of this organised, correct and consistent.

## What is Omni?

Omni manages **settings files** (also called configuration, or config, files). It can:

- keep track of which settings files you have,
- check them for mistakes,
- describe what a correct file looks like, and how that changes from version to version,
- move files from one version to another — forwards and backwards,
- combine many files into one,
- show what really changed between two files, and
- merge two people's changes to the same file.

You don't need to be a programmer to follow along. If you can read a list of days, times and temperatures, you can
do this tutorial.

## Three ways to use Omni

Every step in the tutorial can be done in any of these three ways. Pick whichever suits you — or try more than one.

| Way | Good for | What you need |
|-----|----------|---------------|
| **Web app** | Anyone; nothing to install | A GitHub account |
| **AI assistant (MCP)** | Asking for things in plain English | An AI assistant that supports MCP, such as Claude |
| **Command line (CLI)** | Developers who like a terminal | The `omni` command installed |

## Getting set up

### 1. Fork this repository

Click **Fork** at the top of this page on GitHub. This gives you your own copy to work in.

### 2. Connect your chosen way of working

**Web app**

> 🚧 TODO(web): how to sign in to the Omni web app and open your fork.

**AI assistant (MCP)** and **Command line (CLI)**

1. Clone your fork and open the folder:

   ```bash
   git clone https://github.com/<your-username>/<your-fork>.git
   ```

2. Install the `omni` command.

   > 🚧 TODO: installation instructions.

   Check that it worked:

   ```bash
   omni --version
   ```

3. **AI assistant only:** connect Omni to your assistant. For Claude Code:

   ```bash
   claude mcp add omni -- omni mcp
   ```

   Other assistants: run `omni mcp --help` for their setup commands.

## How the tutorial works

The tutorial is split into **parts**. Each part lives on its own **branch** of this repository, and each one starts
from where the previous part finished. The instructions for a part are in the `README.md` on its branch.

| Part | Branch | What you'll learn |
|------|--------|-------------------|
| 1 | `part-1` | **What have we got?** Packages and tracking your files |
| 2 | `part-2` | **Catching mistakes** Rules (schemas) and validation |
| 3 | `part-3` | **Describing a thermostat properly** Models and versions |
| 4 | `part-4` | **A firmware update** Migrations: how a model changes over time |
| 5 | `part-5` | **Updating a device** Moving files between versions, forwards and back |
| 6 | `part-6` | **One view of the whole house** References and composing |
| 7 | `part-7` | **What changed?** Comparing files |
| 8 | `part-8` | **Two people, one thermostat** Merging changes |
| 9 | `part-9` | **Winter is coming** Putting it all together |

To start a part, switch to its branch:

```bash
git switch part-1
```

(In the web app, choose the branch from the branch selector.)

### Stuck?

Every part has a matching `part-N-solution` branch showing what things should look like at the end. To compare your
work with it:

```bash
git diff part-1-solution
```

Because each part starts fresh from the previous part's solution, you can always move on — even if your attempt
didn't quite work out.

When you're ready, switch to `part-1` to begin.
