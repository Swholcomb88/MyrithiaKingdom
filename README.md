# Myrithia Kingdom

A single-file text RPG. Warrior, Ranger, or Mage — explore 9 regions, fight your way to a legendary weapon, and save your progress right in the browser.

## Files

- `index.html` — the whole game
- `icon.png` — the crest/title art, used as favicon + home-screen icon
- `manifest.json` — lets phones "Add to Home Screen" like an app

## Host it on GitHub Pages (first-time setup)

1. On GitHub, **New repository** → name it (e.g. `myrithia-kingdom`) → Create.
2. Add the three files above to the repo (upload via the web UI is fine, or `git add` / `git commit` / `git push` if you're working locally).
3. Repo → **Settings → Pages** → under "Build and deployment," set Source to **Deploy from a branch**, branch `main`, folder `/ (root)` → Save.
4. GitHub gives you a URL like `https://yourusername.github.io/myrithia-kingdom/` — that's live in a minute or two.

If you'd rather it live as a subfolder of your existing `swholcomb88.github.io` repo (like QuestKeep/SkillKeep), just drop the three files into a new subfolder there instead of a new repo — no Pages settings needed, it just works off the existing one.

## Saves

Saves live in the browser's `localStorage`, tied to that browser + domain:
- Auto-save fires whenever you reach a safe town or finish a fight.
- 3 manual save slots, managed from the **Menu** tab.
- Nothing leaves your device — no backend, no account.

## Playing

- **Adventure** tab — the story, search-the-area, travel, shops, inns.
- **Character** tab — full D&D-style sheet: six stats + modifiers, HP/MP, attack/defense, equipped gear, abilities, pack. Tap items to equip or use.
- **Map** tab — ASCII map of the realm; undiscovered regions show as `???` until you reach them.
- **Menu** tab — save/load slots, abandon run.

Combat: Attack, Defend, class abilities (cost MP), Use Item, or Flee (not against bosses). Each of the three classes has its own legendary trial gated behind a minimum level — win it and you claim a class-locked legendary weapon.
