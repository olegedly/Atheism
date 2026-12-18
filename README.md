# Atheism

A Crusader Kings III mod that introduces **Atheism** as a playable religion of its own.

## Current scope

- A new religious family (`rf_atheism`), religion (`atheism_religion`), faith (`atheism`), and main rite (`atheism`).
- The faith is flagged as created from 867 onward, so it appears in the faith list and the Ruler Designer even before anyone follows it.
- A custom **Atheist** theism doctrine in the main-group doctrine slot, plus an Atheist-friendly hostility profile.
- An intrinsic Atheism trait granting `allow_adopt_any_holy_site`, so Atheist rulers can adopt holy sites venerated by other faiths without needing the Adaptability tenet, a shared faith, or syncretism.
- The tenets **Warmonger**, **Household Gods**, and **Be Fruitful and Multiply**.
- The doctrine profile requested for Atheism: Spiritual Head of Faith, Fundamentalist, encouraged pilgrimages, concubines, unrestricted marriage, dynastic kinslaying as a crime, virtuous witchcraft, criminal same-sex relations, accepted adultery, clerical recruitment, mummification, central sacraments, imperial anointment, no bastards, and accepted monasticism.
- Knowledge of **every religious tenet in the game** for Atheist characters, both at the faith level and at the character level. The character-level grant is hooks-based (game start, conversion, character creation, birth, and a yearly safety net), so it also follows Atheists converted after game start.
- **No default holy sites.** Atheism starts without a main holy site, eminent sites, or regular sites. Its rulers can adopt the holy sites of other faiths to build a sacred geography.
- A patched copy of the vanilla holy-site decisions so Atheist secular rulers can adopt a holy site without a head of faith, clerical puppet, theocracy, piety-level gate, or independent-ruler gate. Atheist adoption is also **free** (0 piety) and has **no cooldown**.
- A visible **Adopt Holy Site** decision in the Decisions tab for landed Atheist rulers, using the same selection widget as the vanilla adoption action. This avoids the vanilla county-view holy-site icon, which does not open the Holy Site window when the player's faith does not already revere that site.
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
| Head of faith | Spiritual (doctrine); no pre-created title |
| Theism | Atheist (custom doctrine) |
| Tenets | Warmonger, Household Gods, Be Fruitful and Multiply |
| Holy sites | None by default; adopt sites of other faiths |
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
common/decisions/50_holy_site_decisions.txt
common/decisions/00_atheism_adopt_holy_site_decision.txt
common/on_action/00_atheism_on_actions.txt
common/scripted_effects/00_atheism_effects.txt
common/script_values/00_atheism_values.txt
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
- Holy-site adoption for Atheists waives the faith-management requirement (no clerical puppet, theocracy, or piety-level 4 gate), the independent-ruler requirement, the piety cost, and the cooldown. The ruler still must control the site's county (or have a vassal hold it), the county must follow Atheism, the site must be active, and the normal kingdom and site-cap rules apply.
- Use **Adopt Holy Site** from the Decisions tab (or open the Holy Site window from the Slavic Pagan faith window and click Adopt there). The small holy-site icon in the county holding view can silently do nothing for an Atheist ruler when the site belongs to another faith; this is a vanilla UI issue, not a requirement failure.
- **Creating a head of faith** depends on having at least one holy site of Atheism controlled by a faithful holder, plus medium piety. Because Atheism starts with no sites, the intended sequence is: adopt a holy site first, then take By God Alone's **Create Head of Faith** decision.
- Household Gods and Be Fruitful and Multiply normally have vanilla selection restrictions, but they are scripted directly as Atheism's core tenets and apply at game start.
- The mod includes a modified copy of vanilla `common/decisions/50_holy_site_decisions.txt`. A future game patch or another mod editing the same file would need this override refreshed.
- Additions to the doctrine/tenet setup generally require a **new game**; existing saves keep religion data that was already generated.
- There are no spread mechanics, events, decisions, holy orders, or new holy sites yet.
