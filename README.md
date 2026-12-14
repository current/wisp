<img src="site/assets/icon-256.png" width="96" height="96" alt="Wisp app icon">

# Wisp

Wisp is a system monitor for macOS that groups processes by app. Chrome's forty
processes are one row, with its CPU, memory, GPU, power, disk and network use,
and you can open that row to see which windows, extensions and helpers the
numbers come from.

Made by [Christopher Dahl](https://christopherdahl.com/about).

[wisp-mac.com](https://wisp-mac.com) · [Changelog](CHANGELOG.md) · [Performance](docs/performance.md) · [Privacy](https://wisp-mac.com/privacy.html)

```sh
brew install --cask current/tap/wisp
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.png">
  <img src="docs/images/overview-light.png" alt="Wisp on a MacBook Pro: the Overview page with CPU, memory, GPU, storage, network, power and temperature cards, and the menu bar dashboard open beside it.">
</picture>

## Why is my Mac slow?

The Why Is It Slow? button on Overview checks memory pressure, swap, CPU use per
app, Spotlight indexing and the dev servers you left running, then lists what it
found with a button to the app. `wisp why` runs the same check in a terminal.

The Hour and Day charts label each spike with the app that caused it.

## Apps

Click an app to open the drawer. It splits the app's memory and CPU between its
windows, extensions, GPU process and helpers. It also lists the hosts the app is
connected to, the data it used this month, its disk use including caches and
containers, and its last hour.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/apps-dark.png">
  <img src="docs/images/apps-light.png" alt="The Apps page with the drawer open for the Aside browser: 58 processes using 9.2 GB of memory, split into windows, extensions, the main process and the GPU.">
</picture>

## Storage

The Storage page splits the disk into apps, developer folders, documents and
System Data. Developer folders include node_modules, DerivedData, Rust target
folders, simulators and VM disks. The page only reads the disk; its Clean Up
button opens the page below.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/storage-dark.png">
  <img src="docs/images/storage-light.png" alt="The Storage page: 429 GB free of 995 GB, and the Developer list with Colima at 48 GB, simulators at 18 GB and node_modules in 46 projects at 14 GB.">
</picture>

## Clean Up

The Clean Up page lists what can go, in tabs:

- Junk: app caches, logs, old macOS installers and .dmg or .pkg files in
  Downloads, Desktop and Documents.
- Developer: Xcode device support, simulators, npm, pnpm, Cargo and uv caches,
  build folders in projects untouched for 30 days, and git worktrees that are
  orphaned or untouched for 30 days.
- Large Files: files over 10 MB by kind, exact duplicates, VM disks and AI
  models from Ollama, Hugging Face, LM Studio and apps that download their own.
- Leftovers: files in `~/Library` from apps you deleted.
- Uninstall: an app with its caches, containers, preferences and launch agents.
  Apps installed with Homebrew can be removed with `brew uninstall --cask`.
- History: what each clean removed.

Each item is labelled Safe to clean or Check first. Loose matches, installers
and large files arrive unticked. Items go to the Trash after a review.
Simulators, Time Machine local snapshots and Homebrew casks can't go to the
Trash. `xcrun simctl`, `tmutil` and `brew` delete them permanently, and the
review lists them apart with a warning. Wisp skips folders a running program is
working in, git repositories with uncommitted changes and apps that are open. It
never uses sudo or empties the Trash.

Scans run only while the page is open. A scheduled clean and a watcher for
deleted apps are in Settings, both off by default.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/cleanup-dark.png">
  <img src="docs/images/cleanup-light.png" alt="The Clean Up page on its Developer tab: 33 GB in 27 items, with Xcode device support at 7.0 GB and npm, Cargo, pnpm, uv, Homebrew and Go caches below, each marked Safe to clean or Check first.">
</picture>

## Other pages

- Battery: health, charge history and the apps that used the most energy.
  Desktop Macs get a Power page instead.
- Login & Background: launch agents, daemons and helpers, with who made each one
  and what it costs. Leftovers from deleted apps are flagged.
- Projects: dev servers and their ports by project. Servers idle for 30 minutes
  are marked.
- Containers: Docker Desktop, OrbStack, Colima, Rancher Desktop and Lima.
- Coding Agents: Claude Code, Codex and others, the folder each one works in,
  and what it costs the Mac.
- CPU, memory, GPU, Neural Engine, network, sound, Bluetooth and sensors, each
  with the apps behind the numbers.

Wisp keeps a day of history by the minute and a year by the hour in
`~/Library/Application Support/Wisp`. It has no analytics or account. Once a
day it asks GitHub for the latest version number, which you can turn off in
Settings, About.

The menu bar item opens a dashboard you can rearrange in Settings.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/dashboard-dark.png">
  <img src="docs/images/dashboard-light.png" width="380" alt="The menu bar dashboard under its menu bar item: CPU at 21%, meters for memory, GPU, power, network, disk and battery, and the five busiest apps.">
</picture>

## Performance

Measured on 3 November 2026 on a MacBook Pro M3 Max with macOS 27.2, Wisp and
Vitals 1.9.7 over the same 90 seconds. CPU is the mean of 90 one-second samples,
as a share of one core.

| Scenario        | Wisp CPU | Vitals CPU | Wisp memory | Vitals memory |
|-----------------|---------:|-----------:|------------:|--------------:|
| Menu bar only   |    0.42% |      0.83% |       19 MB |        238 MB |
| Overview window |    3.03% |      6.41% |       48 MB |        452 MB |
| CPU page        |    3.32% |      5.40% |       57 MB |        245 MB |
| Memory page     |    3.00% |      4.69% |       63 MB |        245 MB |
| Disk page       |    2.89% |      5.42% |       63 MB |        254 MB |

While idle, Vitals woke the CPU 50 to 85 times a second and Wisp under 5 times.
`scripts/perf-suite.py` runs these scenarios. [docs/performance.md](docs/performance.md)
has the method and what Wisp does to stay at these numbers.

## Install

```sh
brew install --cask current/tap/wisp
```

Wisp needs macOS 15 or later on Apple silicon and looks best on macOS 26. It is
signed ad hoc and not notarized. The cask removes macOS's quarantine flag from
`Wisp.app` after installing, so the first launch doesn't stop at Open Anyway. It
also links the `wisp` command.

Without Homebrew, download `Wisp-0.5.0.zip` from the
[latest release](https://github.com/current/wisp/releases/latest), check its
SHA-256 against the release notes, unzip it and drag Wisp to Applications. On the
first launch, open System Settings > Privacy & Security and click Open Anyway,
or run:

```sh
xattr -dr com.apple.quarantine /Applications/Wisp.app
```

To build it yourself with Xcode 16 or later:

```sh
git clone https://github.com/current/wisp && cd wisp
scripts/build-app.sh && open build/Wisp.app
```

### Command line

The app includes a `wisp` command. Homebrew links it for you; with the zip, run:

```sh
ln -s /Applications/Wisp.app/Contents/Helpers/wisp /usr/local/bin/wisp
```

```sh
wisp status              # the machine now and the five busiest apps
wisp apps --sort memory
wisp app Safari          # one app, its processes and the last hour
wisp why                 # what is slowing the Mac down right now
wisp storage             # disk space by kind and what can go
wisp clean               # what Clean Up would remove; --apply trashes the safe items
wisp clean --explain agent-ae2e   # where a row came from: tool, repository, branch, download address
wisp uninstall Slack     # an app and its files in ~/Library; --apply to remove
wisp fans                # fan speeds, temperatures and the fan mode
wisp fans set quiet      # or auto, balanced, max, 60%, or a saved curve
wisp ports               # dev servers by project
wisp agents
wisp docker
```

Add `--json` to pipe the output into `jq`.

### MCP server

`wisp mcp` is an MCP server, so Claude Code or another assistant can ask what is
slowing the machine down:

```sh
claude mcp add wisp -- /usr/local/bin/wisp mcp
```

It can also ask to quit an app or to change the fan mode. Wisp shows you the
request and the reason, and acts only if you agree. It can list what Clean Up and an uninstall would
remove, but it can't remove anything. When the Clean Up page scanned in the last
day, the assistant sees the same rows and ticks you do, so you can ask it where a
row like `agent-ae2e7c6 (t3code)` came from. `explain_cleanable` answers with the
tool that made it, the repository and branch, uncommitted and unpushed work, or
the address a download came from.

### Fan control

The Sensors page sets the fans to Automatic (macOS decides), one of four curves
(Silent, Quiet, Balanced, Cool, each faster than the last), Max, a fixed speed, or a curve of your own that sets fan speed by temperature, as a
percent of each fan's range. Where a curve is at 0%, macOS has
the fans again, so they stop when the chip is cool.

Writing fan speeds needs root, so the first time you turn it on macOS asks for
your password and Wisp installs a helper at
`/Library/PrivilegedHelperTools/app.wisp.fans` as a launch daemon. It runs the
chosen mode every two seconds with Wisp open or not. It takes requests only from
your user account. Any CPU or GPU sensor at 95 °C runs the fans at full speed
until everything is under 85 °C. When the helper stops, the fans go back to
macOS. `wisp fans uninstall` or Remove Fan Helper on the Sensors page removes it.

### Plan limits

Plan limits on the Coding Agents page are off until you turn them on. Wisp asks
each agent's own program for the limits of every account signed in on this Mac.
The program asks with its own sign-in. Wisp never reads a sign-in and sends nothing
itself. The figures are for the whole account, so use in other apps, on other
machines and on the web shows up too. Nothing else needs to be running or set up.

- Claude Code: for each config folder signed in to a claude.ai account (`~/.claude`
  and any `~/.claude-*`), Wisp runs `claude -p` and sends the `get_usage` request
  of its stream-json protocol. No model turn runs and no tokens are used. Hooks,
  MCP servers, slash commands and session saving are off for that run. A Claude
  Code too old for the request is asked for `/usage` instead. Limits show on Pro,
  Max and Ultra plans, including a model's own weekly limit once it is in use.
- Codex: for each `~/.codex*` folder with a sign-in, Wisp runs `codex app-server`
  and asks for `account/rateLimits/read`. Folders that share one sign-in are asked
  once. Codex's session logs fill in between questions.
- Antigravity: Wisp runs `agy -p /usage --output-format json`, which starts no
  agent turn, spends no quota and keeps no conversation. Gemini models share one
  5-hour and one weekly limit, and Claude and GPT-OSS share another pair. Settings,
  Assistants, Antigravity limits picks which of the four AI usage shows. Without
  the CLI, Wisp asks the Antigravity app's language server on 127.0.0.1 while the
  app runs.

Each account is asked every 5 minutes while the figures move, then less often,
down to every 30 minutes while they stay the same. Opening a dropdown or the
Coding Agents page asks any account whose figures are more than 3 minutes old.
Checks pause while the displays sleep. An account whose program does not answer is
asked again after 10 minutes.

If an earlier version of Wisp added itself to a Claude Code status line, that
status line still reports between questions. Turning plan limits off puts the old
status line back. Names that T3 Code gives its accounts, such as "Claude (alt)",
are used when T3 Code is installed.

In the menu bar, AI usage follows the account closest to a limit, or one you pick
under Settings, Menu Bar, Edit. Shows picks the limit: 5-hour or weekly, the two
together (stacked or in a row), or one exact limit such as Antigravity's Gemini
weekly. Add another AI usage item to keep two accounts in the menu bar at once.
An item set to one account is labelled with it ("Codex 10%"). Drag accounts in
the usage dropdown to change their order, there and on the Coding Agents page.

## License

MIT. CPU power channel names come from [macmon](https://github.com/vladkens/macmon)
(see [NOTICE](NOTICE)).
