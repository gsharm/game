# Game (Working Title)

Welcome! This is a collaborative, open-source game development playground for learning, experimenting, and figuring out what we want to build together.

Right now, the **engine, genre, and scope are all intentionally TBD**. Whether you're here to prototype mechanics, doodle concept art, mess around with sound effects, pitch wild design ideas, or learn Git and game dev from scratch — you're in the right place.

---

## Licensing (Plain English)

We keep licensing simple and zero-friction so everyone can explore freely without worrying about legal strings attached:

- **Code → MIT ([`LICENSE`](LICENSE))**: Everything in `src/`, plus scripts, shaders, and build/config files, is licensed under the MIT License.
- **Assets & Docs → CC0 1.0 ([`LICENSE-ASSETS`](LICENSE-ASSETS))**: Everything in `assets/` and `docs/` — art, sprites, audio, 3D models, writing, and design notes — is dedicated to the public domain under CC0 1.0 Universal.
- **No contracts to sign**: There's no CLA or paperwork. By contributing via a pull request or commit, you agree your contribution falls under these terms.
- **Open forever, with a private fork option**: Everything in this discovery repo stays open-source permanently. If a core group forms later and decides to build a serious or commercial release, they're completely free to fork this repo privately and keep their new work closed from that point on.

---

## Contributing via PRs & Private Forks

- **Keep contributions in Git, not chat:** Submit code and assets through GitHub Pull Requests rather than dropping snippets or files in Slack for someone else to copy-paste. PRs keep the commit history clear and automatically license your contribution under this repo's MIT / CC0 terms (via GitHub's "inbound = outbound" rule).
- **Taking a fork private or commercial:** Anyone—solo or as a core team—can fork this repo privately and build a commercial game from it. To keep a commercial release clean:
  - **Code (MIT):** Include a copy of this repo's `LICENSE` file in your release (such as a `LICENSES.txt` file or an in-game open-source licenses screen) if any original MIT code stays in the final build.
  - **Assets (CC0):** No credit or notice required.
  - **Use a fresh name:** Give your commercial game its own title and branding so there is no overlap or confusion with this public learning repo.
  - **The public base stays open:** Everything pushed here remains open-source permanently; all new work in your private fork is yours to keep closed.

---

## One Strict Rule: Third-Party Stuff

To keep our clean MIT / CC0 setup intact, **do not commit**:

- **Copyrighted material you didn't create** (ripped sprites, music, sound effects, artwork, or code copied from somewhere without a compatible license).
- **Paid asset-store packs** (Unity Asset Store, Fab/Unreal Marketplace, paid itch.io packs, etc. — even if you personally bought a license, those licenses don't let us redistribute them publicly here).
- **Copyleft / share-alike libraries or assets** (such as **GPL**, **AGPL**, or **CC-BY-SA**), which conflict with our permissive MIT/CC0 terms.

Stick to things you created yourself, or genuinely compatible free resources (MIT/BSD/Apache-2.0 for code, CC0/Public Domain for assets). When in doubt, ask in Slack before committing!

---

## Repo Layout

Folders are organized so the line between MIT code and CC0 assets stays obvious:

```text
.
├── src/            # Source code, scripts, shaders, build files (MIT)
├── assets/         # Art, sprites, audio, 3D models (CC0 1.0)
├── docs/           # Design notes, ideas, sketches, brainstorming (CC0 1.0)
├── LICENSE         # MIT License (code)
└── LICENSE-ASSETS  # CC0 1.0 Universal (assets & docs)
```

---

## How to Jump In

New to Git or open source? No stress — here's the quick flow:

> **Heads up:** Before diving into something big, drop a quick message in Slack so we don't accidentally build the exact same thing twice!

1. **Clone the repo**
   ```bash
   git clone https://github.com/gsharm/game.git
   cd game
   ```

2. **Create a new branch** for your experiment or idea
   ```bash
   git checkout -b my-cool-idea
   ```

3. **Make your changes** in the matching folder (`src/`, `assets/`, or `docs/`).

4. **Stage and commit your work**
   ```bash
   git add .
   git commit -m "Add quick note on what you made"
   ```

5. **Push your branch**
   ```bash
   git push -u origin my-cool-idea
   ```

6. **Open a Pull Request** on GitHub and share a link in Slack so folks can check it out!

Small prototypes, rough sketches, and half-baked ideas are all welcome. Have fun and build weird stuff.