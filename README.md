# Atheism

A Crusader Kings III mod that introduces **Atheism** as a playable religion of its own.

## Current scope

- A new religious family (`rf_atheism`), religion (`atheism_religion`), faith (`atheism`), and main rite (`atheism`).
- The faith is flagged as created from 867 onward, so it appears in the faith list and the Ruler Designer even before anyone follows it.
- A custom **Atheist** theism doctrine in the main-group doctrine slot, plus an Atheist-friendly hostility profile.
- An intrinsic Atheism trait granting `allow_adopt_any_holy_site`, so Atheist rulers can adopt holy sites venerated by other faiths without needing the Adaptability tenet, a shared faith, or syncretism.
- Existing vanilla doctrines and tenets chosen around reason, law, tolerance, and the natural world.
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
| Head of faith | None |
| Theism | Atheist (custom doctrine) |
| Tenets | Legalism, Adaptability, Sanctity of Nature |
| Main holy site | Alexandria |
| Clerical function | Alms and pacification |
| Pluralism | Pluralistic |
| Gender | Equal |

## File overview

```text
common/religion/
  doctrine_types/00_atheism_doctrines.txt
  faith_types/00_atheism.txt
  religion_family_types/00_atheism_family.txt
  religion_types/00_atheism.txt
  rite_types/00_atheism_rite.txt
  rite_icons/00_atheism_rite_icons.txt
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
- There are no spread mechanics, events, decisions, holy orders, or new holy sites yet.
