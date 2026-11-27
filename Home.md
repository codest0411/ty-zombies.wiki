# 🧟 Welcome to the ty-zombies Wiki

**ty-zombies** (`tyzombie` CLI) is a fast, tactical terminal typing survival game built in Python with zero external runtime dependencies (beyond `windows-curses` on Windows).

---

## 🚀 Installation & Updating

```bash
# Install with pip
pip install ty-zombies

# Or install isolated with pipx
pipx install ty-zombies

# Update to the latest version
pip install --upgrade ty-zombies
```

Run the game from anywhere:

```bash
tyzombie
# or
python -m tyzombie
```

---

## 🎮 Game Modes

1. **Campaign (8 Levels):** Escalating stages from *The Quiet Street* to *Zombie Apocalypse* with 3-star ratings and unlockable Level Select.
2. **Endless Survival (`--mode survival`):** Infinite waves with a Boss every 3rd wave.
3. **Sentence Siege (`--mode sentence`):** Type full multi-word sentences (including spaces) and Boss Paragraphs. Build a **Word Streak**, earn `+250` **Perfect Sentence** bonuses, and gain a free power-up charge every 3 perfect sentences.
4. **Daily Challenge (`--mode daily`):** Deterministic daily seeded run shared by date (`YYYY-MM-DD`).
5. **Sandbox & Mutators (`--mode sandbox --seed 4242`):** Shareable seeds + 4 toggleable mutators (`Hyper Horde`, `Glass Barricade`, `Dense Mist`, `Pure Typing`).

---

## 🎹 Controls

| Key | Action |
|---|---|
| `a`–`z`, `space` | Lock on and type the zombie's word or sentence |
| `Tab` | Switch target to the next closest zombie |
| `Backspace` | Drop your current target |
| `1` | **Freeze:** stops all zombies for 5 seconds |
| `2` | **Bomb:** destroys the 4 closest non-boss zombies |
| `3` | **Repair:** restores +2 barricade HP |
| `/` | **Assist:** locks onto the closest zombie |
| `Esc` | Pause menu (`M` mute/unmute, `Q` save & quit) |

---

## ⚙️ CLI Flags & Custom Packs

```bash
tyzombie --mode sentence          # Jump straight into Sentence Siege
tyzombie --mode daily             # Play today's Daily Challenge
tyzombie --record                 # Print your latest / best ASCII run card
tyzombie setup-shell              # Add PowerShell / Bash / Zsh alias
tyzombie --version                # Show installed version
```

- **Save Data:** Stored in `~/.tyzombie/data.json` (override with `TYZOMBIE_DATA_DIR`).
- **Custom Word/Sentence Packs:** Drop `.txt` files (one word or sentence per line) into `~/.tyzombie/packs/`.

---

**ty-zombies** (MIT License) • [GitHub](https://github.com/codest0411/ty-zombies) • [PyPI](https://pypi.org/project/ty-zombies/) • [Changelog](https://github.com/codest0411/ty-zombies/blob/main/CHANGELOG.md) • [Roadmap](https://github.com/codest0411/ty-zombies/blob/main/ROADMAP.md) • [Report a Bug](https://github.com/codest0411/ty-zombies/issues/new?template=bug_report.md)