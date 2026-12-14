
LCARS Character Translator — v7.7 Changelog

• JSON Export & Cross-App Serialization (exportCharJSON): Added full character sheet export to .json capturing charState across all supported rulesets (TSR Marvel FASERIP, FASA Star Trek, Star Frontiers, Palladium Robotech, Mongoose Traveller, Star Wars D6, DC Heroes, and DC Universe WEG), plus top-level compatibility fields (species, rank, arch, trait, savedSourceSystem) for direct import into the LCARS Relationship & Social Web Generator and external bridge crew apps.
• JSON Import & State Restoration (importCharJSON): Fixed file reader execution and added deep-merge state restoration (Object.assign) so loaded .json files preserve newer ruleset sub-objects, restore the active sourceSystem and edition dropdowns, prevent DOM overwrite via renderAll(true), and trigger confirmation diagnostics.
• Extended Panel & UI Controls: Integrated extended character builder controls and attribution metadata (Built with Google AI) for public hosting and bridge crew creation workflows.
LCARS Multi-System Character Generator & Biographical Dossier (v7.6)

A standalone, single-file LCARS-styled tabletop RPG character generator covering 8 classic science-fiction and superhero roleplaying systems. Built as a zero-dependency local HTML application—no internet connection, server setup, or installation required.
Companion Play-Aid Notice: This utility is a non-commercial companion play-aid designed to speed up character creation and NPC generation. It contains no copyrighted rulebook text, game mechanics, or full power/skill descriptions—players and Game Masters will still need the official rulebooks for each system to play.

Quick Start (How to Run)

1. Download LCARS_Character_Generator_v7_6.html to your computer.
2. Double-click the file to open it in any modern web browser (Chrome, Firefox, Edge, or Safari).
3. Select your Source Ruleset and Source Edition from the top LCARS toolbar and click Generate Random Character—or customize any attribute, skill, power, or biographical detail manually.

Supported Tabletop RPG Rulesets (8 Systems)

1. TSR Marvel Super Heroes (FASERIP)
	• Basic Set (1984), Advanced Set (1986), and Ultimate Powers Book (1987)
	• Full FASERIP ranks, Origin generation, Powers, Talents, Contacts, Resources, and Popularity
2. FASA Star Trek RPG
	• 1st Edition (1982), 2nd Edition (Dept. Allocation), Klingons, Romulans, Orions, and Merchant Marine sourcebooks
	• Species-accurate attributes, Academy/Service tours, OER ratings, and skills
3. TSR Star Frontiers RPG
	• Alpha Dawn, Knight Hawks, and Zebulon's Guide to Frontier Space
	• Human, Dralasite, Vrusk, and Yazirian species, Primary Skill Areas (PSAs), and Chrono credits
4. Palladium Books: Robotech RPG
	• All 8 classic Robotech & Macross II books (Macross, RDF Manual, Zentraedi, Southern Cross, Invid Invasion, Return of the Masters, New Generation, Macross II)
	• Full-size Giant vs. Micronized Zentraedi/Zentran/Meltran scaling, O.C.C.s, and 3D6 attributes
5. Mongoose Traveller (3rd Imperium)
	• Lifepath Term generation (18 + 4 yrs/Term), UPP hex profile (STR..SOC), Assignments, Ranks, Benefits, Credits, Ship Shares, and Third Imperium alien species (Aslan, Vargr, Hiver, K'kree, Droyne, Zhodani, Vilani, Solomani)
6. Star Wars: The Roleplaying Game (West End Games 1st Edition)
	• Core Rulebook templates (WEG 40001, 1987), Galaxy Guide 4: Alien Races (WEG 40041), and youth/Youngling templates
	• 1E attributes (DEX, KNO, MEC, PER, STR, TEC), 7D skill allocation, Force skills (Control, Sense, Alter), and alien species phenotypes
7. DC Heroes RPG (Mayfair Games)
	• 1st Edition (1985), 2nd Edition (1989), and 3rd Edition (1993)
	• Logarithmic Attribute Points (APs), Backgrounds, Motivations, Wealth tiers, Hero Points, Powers, Skills, Advantages, and Drawbacks
8. DC Universe RPG (West End Games, 1999 — Legend System)
	• Power Levels 1–5, Tech Levels, Body Points, Speed, Attributes (REF..PRE), Skills, Powers, Advantages, and Disadvantages

Key Features

• Two Integrated LCARS Console Views:
	• Character Generator // Stat Block: Interactive ruleset builder with live stat, skill, power, and equipment editing.
	• Personnel & Biographical Dossier: Automatically generates culturally matched names, age & life stages (Infant through Elderly), species-accurate height/weight, eye/hair/skin phenotypes, homeworlds, occupations, and family/household backgrounds synced directly to your character's stats.
• Generation Locks:
	• LOCK ORIGIN: Keep your chosen Origin, Career, Template, or O.C.C. fixed while re-rolling stats and background details.
	• LOCK GENDER: Lock gender selection across random rolls.
• Export & Save Options:
	• Copy Markdown Sheet: Copies a clean, formatted Markdown character sheet + biographical dossier to your clipboard for Discord, VTTs, or campaign notes.
	• Save JSON / Load JSON: Export any character to a portable .json file and reload it anytime.

Reporting Edge Cases & Feedback

Current release v7.7 (Single-System Public Edition)
Because this generator spans 8 distinct game engines, dozens of sourcebooks, and 6 biological life stages, community playtesting helps catch rare edge cases. If you spot an unusual stat, age, or species interaction, please share:
1. The Version (v7.6)
2. The Source Ruleset & Edition selected
3. The Species, Age/Life Stage, and Origin/Template rolled

Disclaimer

Non-commercial fan-made tabletop RPG utility provided free of charge for personal gaming use. Not affiliated with or endorsed by Marvel Entertainment, TSR, Wizards of the Coast, Paramount Global/CBS, FASA Corporation, Palladium Books, Harmony Gold, Mongoose Publishing, Lucasfilm, West End Games, or DC Comics / Warner Bros. All referenced game titles, rulesets, and trademarks belong to their respective owners.
