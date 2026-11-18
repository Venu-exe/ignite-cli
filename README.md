# Ignite CLI 🔥

A cinematic command-line tool that **burns** your files into digital ashes before actually deleting them from your system.

Ever typed `rm file.txt` and felt it was too boring? Now `ignite file.txt` lets you watch your words catch fire — white-hot, then yellow, orange, red — crumble into ash while embers drift away on the wind, before vanishing into the void.

![Ignite burning a file mid-animation](screenshot.png)

## Features

- **Cinematic Deletion** — full RGB truecolor flames that propagate from the bottom up, frame by frame.
- **Living fire** — every character flickers through six stages: ignition → flame → blaze → ember → ash → void.
- **Drifting embers** — sparks lift off the fire and float upward, leaning with the `--wind`.
- **Multiple files** — burn a whole list in one ceremony.
- **Script-friendly** — when output isn't a terminal, the animation is skipped and files are deleted directly.
- **Safety first** — a confirmation prompt by default, and directories are refused.
- **Permanent** — just as permanent as `rm`: no trash bin, no undo. (This simply unlinks the file; it does not securely shred the underlying disk blocks.)

> Best experienced in a terminal with truecolor support (most modern terminals qualify). Requires Python 3.7+, no third-party dependencies.

## Installation

```bash
# Clone the repository
git clone https://github.com/Venu-exe/ignite-cli.git
cd ignite-cli

# Make it executable
chmod +x ignite

# (Optional) Add it to your PATH to use it anywhere
sudo cp ignite /usr/local/bin/ignite
```

## Usage

Simply run ignite followed by the file you want to destroy:

```bash
./ignite secrets.txt
```

### Options

```bash
# Skip the confirmation prompt
./ignite -y secrets.txt

# Burn several files at once
./ignite -y report.txt notes.txt draft.md

# Speed up the fire (2x)
./ignite --speed 2.0 secrets.txt

# Lean the flames with the wind
./ignite --wind 0.8 secrets.txt
./ignite --wind -0.5 secrets.txt

# View all options
./ignite --help
```

Enjoy the fireworks! 🎆
