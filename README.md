# Atheism

A Crusader Kings III mod that introduces **Atheism** as a playable religion of its own.

## Current scope

- A new religious family (`rf_atheism`), religion (`atheism_religion`), faith (`atheism`), and main rite (`atheism`).
- The faith is flagged as created from 867 onward, so it appears in the faith list and the Ruler Designer even before anyone follows it.
- A custom **Atheist** theism doctrine in the main-group doctrine slot, plus an Atheist-friendly hostility profile.
- An intrinsic Atheism trait granting `allow_adopt_any_holy_site`, so Atheist rulers can adopt holy sites venerated by other faiths without needing the Adaptability tenet, a shared faith, or syncretism.
- The tenets **Warmonger**, **Ecclesiarchy** (`tenet_pentarchy`), and **Carnal Exaltation**.
- The doctrine profile requested for Atheism: Spiritual Head of Faith, Fundamentalist, encouraged pilgrimages, concubines, unrestricted marriage, dynastic kinslaying as a crime, virtuous witchcraft, criminal same-sex relations, accepted adultery, clerical recruitment, mummification, central sacraments, imperial anointment, no bastards, and accepted monasticism.
- Knowledge of **every religious tenet in the game** for Atheist characters, both at the faith level and at the character level. The character-level grant is hooks-based (game start, conversion, character creation, birth, and a yearly safety net), so it also follows Atheists converted after game start.
- Three eminent holy sites (`alexandria`, `baghdad`, `cordoba`) and four regular holy sites (`rome`, `constantinople`, `jerusalem`, `toledo`).
- A custom golden atom faith icon and matching doctrine icon.
- English localization for all new religion, faith, rite, family, doctrine, and deity/terminology keys.

The religion deliberately has **no starting counties or characters** yet. The world's starting rulers keep their vanilla faiths; Atheism is available as a created faith and can be chosen in the Ruler Designer. This keeps the initial addition non-destructive while leaving a clean base for spread mechanics later.

## Playing it

1. Enable **Atheism** in the CK3 launcher (it is already registered in the local mod list).
2. Restart CK3 if it was already running when the mod was added.
3. Either create a ruler in the Ruler Designer and select **Atheism** as their faith, or with debug mode enabled use the console on your character:

```text
set_faith atheism
```

## Core setup

| Aspect | Choice |
| --- | --- |
| Religion | `atheism_religion` |
| Family | `rf_atheism` |
| Faith | `atheism` |
| Head of faith | Spiritual (doctrine); no pre-created head-of-faith title |
| Theism | Atheist (custom doctrine) |
| Tenets | Warmonger, Ecclesiarchy, Carnal Exaltation |
| Main holy site | Alexandria |
| Clerical function | Recruitment |
| Pluralism | Fundamentalist |
| Gender | Equal |
| Marriage | Concubinage |
| Consanguinity | Unrestricted Marriage |
| Pilgrimage | Encouraged |
| Funeral | Mummification |
| Sacraments | Central |
| Coronation | Imperial Anointment |
| Bastardry | No Bastards |
| Monasticism | Accepted |
| Kinslaying | Dynastic is Criminal |
| Witchcraft | Virtuous |
| Same-sex relations | Criminal |
| Adultery | Accepted |
| Holy site adoption | Any faith's holy sites (`allow_adopt_any_holy_site`) |

## File overview

```text
common/religion/
  doctrine_group_types/00_atheism_doctrine_groups.txt
  doctrine_types/00_atheism_doctrines.txt
  faith_types/00_atheism.txt
  religion_family_types/00_atheism_family.txt
  religion_types/00_atheism.txt
  rite_types/00_atheism_rite.txt
  rite_icons/00_atheism_rite_icons.txt
common/on_action/00_atheism_on_actions.txt
common/scripted_effects/00_atheism_effects.txt
history/faiths/00_atheism.txt
gfx/interface/icons/
  faith/atheism.dds
  faith_doctrines/doctrine_atheist.dds
  faith_doctrines/atheist_hostility_doctrine.dds
localization/english/atheism_l_english.yml
```

## Notes for future work

- English localization is the only language included for now.
- The custom theism doctrine is intentionally pickable by other religions too; it can later be restricted, expanded, or paired with a custom tenet/doctrine suite.
- Holy-site adoption still uses the normal By God Alone requirements: the ruler must control the site's county, be able to manage the faith's holy sites, have capacity under the religion's holy-site cap, and pay the piety cost/cooldown. Only the "same/shared/syncretic faith" restriction is waived for Atheism.
- Vanilla's reform UI marks **Ecclesiarchy** and **Fundamentalist** as mutually exclusive. Both are still set on Atheism at game start; only the reform UI's compatibility warning is affected.
- The Spiritual Head of Faith doctrine is set, but no head-of-faith title is pre-created. Use By God Alone's **Create Head of Faith** decision in-game to establish one.
- Additions to the doctrine/tenet setup generally require a **new game**; existing saves keep religion data that was already generated.
- There are no spread mechanics, events, decisions, holy orders, or new holy sites yet.
