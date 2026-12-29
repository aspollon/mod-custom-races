# mod-custom-races

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [简体中文](README.zh-Hans.md)

More playable races for **Conquest of Azeroth** (CoA), an AzerothCore module.

> **Using CoA Custom?** You need this module on your server: CoA Custom brings the races to the game client, this
> module makes them playable on the server. AFK Realm installs it together with mod-classic-classes (`requires` in
> `afk-realm.json`), which the human-based races need for druids and the other classic classes.

The game client of Conquest of Azeroth already carries the models, skins and hair of many races no player can choose:
Goblins, Worgen, Pandaren, Vulpera, Vrykul and more. This module makes them playable. It brings no models or textures
of its own: its client patch is built from the player's own game client.

**Status: test version.** The Goblin was played from character creation into the world; the other races are built the
same way and wait for their test.

## The races

The races are not fixed by the module: they are the races of the game client. The setup page of AFK Realm reads them
from the player's own client - every race beyond the ten stock races it has a body for - and writes what the server
and the client patch need of each into `mod_custom_races.conf` (`CustomRaces.<race>.*`). After an update of the game,
opening the page again reads them anew. None is on by default: each realm chooses its own (`CustomRaces.Races`).

In the CoA client these are 22 races, and the module adds the High Elf, made from the Blood Elf:

| Shows armour, male and female | Male only (the game has no female model) | Shows no armour | Not tried yet |
|---|---|---|---|
| Goblin, Zandalari Troll, Worgen, Kul Tiran, Vulpera, Pandaren, High Elf, Earthen, Drakkari Troll | Fel Orc, Broken, Vrykul, Tuskarr, Taunka, Forest Troll, Ice Troll, Skeleton, Northrend Skeleton, Troglodyte, Thin Human | Naga | Leper Troll, Human Cultist |

A race the module knows nothing about (from another client, or a later version of this one) is offered all the same,
under "Not tried yet", leaning on the stock race its name suggests.

**Race numbers.** Races are bits of a 32-bit mask, so the game knows race numbers up to 31. A race whose row in the
client's race table is below 32 keeps that number (six in the CoA client). The others take one of the numbers no row
has (15 in the CoA client: 14, 15, 17, 18, 21-31) when they are switched on (`CustomRaces.<race>.Id`): at most that
many of them can be on at once. A race switched off keeps its number, so its characters get their race back; giving
up the number (setting it to 0) frees it for another race, and the characters of the race stay their base race for
good.

**Helmets** are models made for each race (`Helm_X_<prefix><M|F>.m2`); a race without the model of a helmet shows
the blue and white placeholder cube instead. A race that has (nearly) all of them keeps its own; one with none or only
some (helmets for a few items, as Esteria's or Eunoia's races bring them) wears the helmets of its base race, as CoA
Custom does it (`CustomRaces.<race>.HelmetPrefix`, which the setup page sets from what the client and the race pack
carry). Only a race with no base race to borrow from keeps its helmets hidden (`OwnHelmets = 0`). Characters whose
helmets an older version hid get them back once at their next login (bots always; a player who hides his helmet
afterwards keeps it hidden).

**A new number** for a race (AFK Realm gives an Esteria race the number CoA Custom's appearance DLL knows it by): its
characters move along at the next start instead of staying behind as their base race (`custom_races_number` keeps
the number each race had).

**Races from other clients.** Other game clients and repacks bring races the CoA client does not have (Void Elf,
Dark Iron Dwarf, Lightforged, Nightborne and more). Gathered into a race folder - one folder per race, with its rows in
`race.json` and its models and textures in `files\` - AFK Realm offers them on the setup page next to the races of
the client (`CustomRaces.ImportFolder`, `CustomRaces.<race>.Import = 1`). Their rows go into the client patch, their
files into an archive of their own for each race (`Data\patch-ZY<number>.MPQ`). The module ships none of these
files: the race folder is the player's own. AFK Realm makes it from any client the player has ("Create race packs from
a client"), so the big clients can go afterwards.

**More than 31 races.** The game client knows race numbers up to 31. With a 64-race patch of the client (the
`dinput8.dll` of CoA Custom, based on wxl-races-patcher by Dokman, from the original module by Furioz420) it knows up
to 63: `CustomRaces.MoreRaces = 1` and `CustomRaces.MoreRacesFile`. AFK Realm puts the DLL next to `Ascension.exe`
while this is on; the module ships no DLL. Importing a CoA Custom pack in AFK Realm 1.0.51 and newer finds its
`dinput8.dll` in `files\client`, `client_root`, the pack root or the race folder's `_Client` copy and switches
`CustomRaces.MoreRaces` and `CustomRaces.HighRaces` on automatically. Both also have visible switches on the race
page. If the CoA pack folder is deleted after installation, AFK Realm uses the `dinput8.dll` already next to
`Ascension.exe` and keeps the installed client-root files. An imported CoA race keeps its CoA number (Gnoll 83,
Sethrak 82, Saberon 97, ...) even then; `CustomRaces.HighRaces` must be on for numbers above 63.

**Loading screens.** With a CoA Custom client chosen, the module brings CoA Custom's loading screen (the Ilusixn
Custom Races artwork) for every map, with a small `powered by AFK Realm` badge in the lower left. A stock client keeps
the original WoW loading screens. The module's client patch uses a later archive than CoA Custom's `patch-ZZZD.MPQ`
so the CoA screens and badge are not overridden. The artwork stays credited to CoA Custom/Ilusixn.

**Wardrobe preview.** CoA's `Ascension_AppearanceUI` builds its background atlas from the race name
(`transmog-background-race-<race>`). Only the ten stock races have such an atlas. For a custom race the
`SetAtlas` call throws in `OnLoad` before the category callbacks are registered, and the Wardrobe preview then
stops updating when an item is selected. The `AFKAppearanceFix` add-on keeps the stock atlas for its race and
uses a stock background only when the atlas is missing; it ships with the module's client add-ons.

Race masks are 32 bits wide, so the core patch gives a race above 32 the bit
of its base race (`RaceMaskOf`): it may do what its base race may do. Without MoreRaces a race above 31 stays off.

CoA Custom 1.9 and newer draw the Esteria appearance rows in the character creation themselves
(`COA_EsteriaRefresh`). `client/CustomRaces.lua` detects that and does not add the old second set of rows; older
clients still get the rows from the module.

**The character creation of the Ascension client** needs rules for the skins, faces, hair and underwear of every
added race, or it crashes or paints wrong textures: every row playable, a face and an underwear for every skin colour,
women's rows for races that only have men, one sorted block per race, HD rows on the ids of their plain rows, and
empty textures pointing at a NUL byte (offset 0 of the client's string block is the Human male skin). These were found
by ilusixn for CoA Custom (https://github.com/ilusixn/azerothcore-wotlk-coa); the client patch applies them to every
race of the module.

**Icons** on the race choice: the race's own icon from the race folder (`_Icons\CoA_Race_<race>.blp`), shown with the
same round mask as the stock portraits. **Placement**: the stock races keep a column at the edge of their side, the
added races get columns of their own next to it, from the top.

**Portraits** on the race choice are round like those of the stock races: an older round portrait of the game (Goblin,
Worgen), an icon of the game with the round portrait mask, or the round portrait of its base race.

## What a new race is

Each race leans on a stock race, its **base race** (`CustomRaces.<race>.Base`, any of the ten stock races):

- **Start**: where a new character of its base race starts, with its first items and action bars.
- **Faction**: that of its base race. A Goblin leaning on the Human plays for the Alliance.
- **Stats and racial abilities**: those of its base race, and the racial abilities of CoA its base race gets.
- **CoA Custom's racial abilities**: CoA Custom has them compiled into its server (`CoaCustomRacials.h`), so this module carries the table in `races.json` (`coaCustom`, made by `tools/coa_custom_racials.py` from CoA Custom's source). AFK Realm gives each race the racials CoA Custom gives its race number and writes the rows of those spells - from the server data folder, the race folder or the game client - into `CustomRaces.RacialsFolder`. Their code - the racials Spell.dbc alone cannot express: scaled damage and healing, charges, Mole Machine, Holo, the Dracthyr bloods and so on - is CoA Custom's own, taken over in `src/coa_racials` (from its branch coa-custom-1.8), and so are its rows of them (`data/coa-custom/racials.sql`: spell rows, script bindings, procs) and the objects they summon (`data/sql/db-world`).
- **Quests, items, reputations and skills**: whatever its base race may do, the new race may do too. This is lent in
  memory when the server starts; the world database is not changed for it.
- **Outfits**: the start outfits of its base race, and in the character creation the showcase of the classes of CoA.
- **Classes**: the 21 classes of CoA and the nine classic classes of mod-classic-classes - 30, the most the character
  creation takes for a race.
- **Looks**: its own, from the game client (the core patch lets a character wear a model above number 65535, as
  most of these races have). Races without a female model are male: the character creation offers no
  female, and the random bots of the race are made men.
- **Voice**: the voice of its base race at the emotes (`/silly`, `/joke`, `/laugh` and so on). The game client speaks
  voices for the stock races only, none for a race of the module, whatever a patch brings it - so the voice rows of its
  base race are lent (`emotetextsound_dbc`) and the server sends the sound. Read are `EmotesTextSound.dbc` and, where
  the data folder has it, the client's HD voice table `HDEmotesTextSound.dbc` (the laughter and crying lines sit
  there); the HD row is the one that counts.
- **Camera**: the character creation shows a race in the scene of its base race, with its camera; a race much taller
  than its base race (the Highmountain Tauren) stood half out of the picture. AFK Realm measures how tall the models
  stand (from their model files) and the camera goes a little back and up by how much taller the race is, in the
  choice of race and class, in the customization and in the character selection; the zoom onto the face goes less
  far.

The random bots of mod-playerbots are made in the new races too: they take a race from the races the server offers,
and their side from the core's race table.

## Everything can be taken back

- **A race switched off** (or the whole module, `CustomRaces.Enable = 0`): at its next start the server removes the
  rows of that race. Its characters - players and bots - play their base race until the race is on again; their race
  and looks are kept aside in the table `custom_races_moved` of the character database, and they get them back when
  the race is switched on again.
- **The module removed** through AFK Realm: AFK Realm runs `data/sql/remove`, which does the same for all races of the
  module, and undoes the module's patch with the next build.
- **The game client**: the client patch only adds files to the patch AFK Realm builds (`Data\patch-Y.MPQ`); without
  the module the patch no longer has the races. The one exception is the game exe of CoA Custom, which already
  carries its own Esteria patch: `tools/customize_extra_patch.py` adds one small thunk there so the customize
  packet can carry the sixth appearance value described above. Keep the previous `Ascension.exe` beside it; the
  tool refuses an unknown client instead of guessing.

  AFK Realm 1.0.50 and newer do this automatically for a recognised CoA Custom 1.9 client root. It applies the
  fingerprint-checked thunks to temporary copies of `Ascension.exe` and `EsteriaAppearance.dll`; the files in the
  pack are not changed. Both the installed client and the exported ZIP use the patched copies. An unknown or
  already patched file is left untouched. The tools remain for checking, for another client build, or for
  preparing a pack by hand.

## Settings (`mod_custom_races.conf`)

| Option | Default | |
|---|---|---|
| `CustomRaces.Enable` | 1 | The races of `CustomRaces.Races` can be created and played. |
| `CustomRaces.Races` | (none) | The races that are playable, by key (the English name without spaces), for example `Goblin Worgen Vrykul`. |
| `CustomRaces.<race>.Base` | by name | The stock race it leans on: start, quests, stats, racial abilities and faction. |
| `CustomRaces.<race>.Id` | its own | Its race number: its own below 32, otherwise one of the free numbers. |
| `CustomRaces.HighRaces` | 0 | For the game of CoA Custom (its `Ascension-b.exe`): race numbers up to 127, and its races keep the numbers CoA Custom gave them, which its `EsteriaAppearance.dll` knows them by. |
| `CustomRaces.<race>.Appearance` | 0 | The looks it keeps beyond the five bytes of the game: 1 a sixth byte (Highmountain Tauren, Earthen), 2 a 64-bit number (Haranir). Stored in `characters.extraAppearance` (added by `data/sql/db-characters`), sent with the character list (marks HXE1/HXE2) and to the players nearby, as CoA Custom's server does. |
| `CustomRaces.<race>.Source`, `.Copy`, `.Name`, `.Prefix`, `.File`, `.MaleDisplay`, `.FemaleDisplay`, `.MaleOnly`, `.FemaleOnly` | from the client | Its row in the client's ChrRaces.dbc and what it holds; written by the setup page. |

### The sixth value in the customize screen

The stock client's `CMSG_CHAR_CUSTOMIZE` has exactly gender and the five ordinary appearance bytes. The full
Esteria selector shows the sixth value in the creation, but a later customize used to leave the saved
`extraAppearance` untouched. `patches/core-customize-extra.patch` makes the server read it, and
`tools/customize_extra_patch.py` adds a thunk to CoA Custom's patched `Ascension.exe` that appends it. The bytes
come from the same `HighmountainFields` the preview uses: one byte for Highmountain/Earthen, eight bytes plus the
`HRC1` trailer for Haranir. The tool also sets `EsteriaAppearanceContext` before the character-select hook, so a
cold start resolves the Esteria sections like the preview. It deliberately leaves the unit hooks alone; they also
run for NPCs and bots, and a non-character pointer there crashed the client when entering the world.

For the client start crash, the client root needs a `dxvk.conf` **without**
`dxvk.enableGraphicsPipelineLibrary`/`dxvk.trackPipelineLifetime`; those made the Esteria texture loader crash on
a cold start. The supplied `d3d9.dll` (DXVK 2.7.1) belongs beside it. No DBC rows are changed for this.

CoA Custom 1.9's `EsteriaAppearance.dll` also starts its texture worker before the D3D9 device and its first
texture objects are ready. That is the remaining timing crash: it happens before login, and another GPU program
hides it. `tools/esteria_start_delay.py` adds a ten-second wait to the worker start (DLL RVA `0x41EF8`) as a
version-checked workaround. The proper source fix is to queue the worker until the renderer signals that the D3D9
device is ready; the tool is only for the current 414,720-byte DLL and refuses another build.

The tool also removes the base relocation of the replaced `push` (RVA `0x41EFB`): the DLL is built for ASLR, and
loaded at another address Windows would add the difference inside the new jump. The ten-second version of
AFK Realm 1.0.64 to 1.0.66 had lost the `pushad` of its thunk and crashed the client before login itself.

AFK Realm 1.0.67 and newer apply this delay automatically to a temporary copy of the same DLL (and repair a DLL that
carries an earlier version); the client root
still supplies the `dxvk.conf`, DXVK 2.7.1 `d3d9.dll` and the equipment-fitting files. If CoA Custom replaces the
DLL with a build whose fingerprint differs, AFK Realm deliberately leaves it alone and the tool or an upstream fix
is needed.

### Two forms and Retail looks (CoA Custom's x64 client)

CoA Custom 1.9.3 and newer keep a Worgen's or Dracthyr's second form (Human, Visage), the full Retail
customization and the body sliders apart from the five stock bytes, in `character_form_look`,
`character_retail_look` and `character_body_shape` (created by the core patch, in the core's own character updates). CoA Custom's own
`worldserver.exe` saves them; a server built from the CoA core did not, so the second form was gone after every
login. `patches/core-race-forms.patch` adds the client's messages (`CMSG_ESTERIA_FORM_LOOK` 0x525, its answer 0x577,
`SMSG_ESTERIA_RETAIL_LOOK` 0x576, `SMSG_ESTERIA_BODY_SHAPE` 0x575), stores the looks a new character brings,
sends them with the character list (RLE1, RLP1, BSE1) and to every player in view, and makes Visage (Dracthyr)
and Two Forms (Worgen and Ethereal, 110690, `data/sql/db-world`) switch between the two saved forms. Ported from CoA Custom's
`races-core.patch` (CoA Custom 1.9.5); the wire format is its `RetailLookWire.h` / `BodyShapeWire.h`, kept verbatim.

A race change, faction change or customization keeps the looks right as well (CoA Custom's own server did not): the
client sends the new Retail look and body sliders at the end of those packets too, and they are stored with the
change. A new race drops the looks of the old one, a new sex the parked form; before, a character changed to
Dracthyr or Worgen kept the default look and a broken second form.

## Install

**With AFK Realm** (0.9.1 or newer): *Modules*, add the module, build. *Modules › Custom races* chooses the races and
their base races and gives them their numbers; *Modules › Game client › Install* builds the client patch from your
game client and puts it into your game. Every player needs the client patch (*Export as ZIP* gives it to the others).

**By hand:** copy the module into `modules/` of the CoA core, apply `patches/core-custom-races.patch`, then
`patches/core-customize-extra.patch` and `patches/core-race-forms.patch`, build, set the
options (the values of each race from the client's `ChrRaces.dbc`; the `.conf.dist` shows them for the Goblin). The client patch is an MPQ that loads after the client's own (for example `Data\patch-Y.MPQ`); what it holds
for each chosen race is described in `afk-realm.json` (`client.patch`, one set of changes done `forEach` race): the race's row of `ChrRaces.dbc` made playable for
the faction of its base race (copied to its number when it has none of its own), its classes in `CharBaseInfo.dbc`,
its skins, hair and beards copied to its number (`CharSections`, `CharHairGeosets`, `CharacterFacialHairStyles`,
`CharHairTextures` and their HD tables), names in `NameGen.dbc`, and the outfits of its base race
(`CharStartOutfit.dbc`, `CharacterCreationClassDetails.dbc`), and `client/CustomRaces.lua` after `CharacterCreate.xml`
in `Interface\GlueXML\GlueXML.toc`.

## For the module's makers

What the module knows beyond the client is kept in one table, `tools/races.py`: the base race that fits, how
a race looks in game, a rating, a better portrait, and races made from another (the High Elf). Running it writes
`races.json` (for the setup page of AFK Realm), the client patch in `afk-realm.json`, the part of
`client/CustomRaces.lua` between `@KNOWN BEGIN` and `@KNOWN END`, and `data/sql/remove`.

## Status

Test version. Compiled against the CoA core of 10 October 2026 together with its patch; the client patch built from
the CoA client of the same date.

## Languages

`lang/<code>.json` carries the texts AFK Realm shows of this module (its option descriptions, the names and reasons of `afk-realm.json`, the race names) in German, French, Spanish, Portuguese (Brazil), Russian and Simplified Chinese. AFK Realm's `tools/lang.py --module <folder> check` lists what a change left untranslated.
