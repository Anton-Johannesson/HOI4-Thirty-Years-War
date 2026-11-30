# HOI4 Thirty Years' War

This repository is an early total-conversion prototype for a 1618 bookmark. Eleven custom tags, partial country/state history, a Bohemian opening focus, and a scripted chronology are present. The vanilla HOI4 map and most vanilla countries remain, so this is not yet a complete Europe-wide campaign.

## Current campaign content

- Start date: 23 May 1618, the Prague Defenestration.
- Bohemian focus choices cover the estates' liberties, Protestant support, the crown question and mobilisation.
- The event chronology covers the Bohemian revolt and crown crisis, White Mountain, the Danish and Swedish interventions, French entry, and Westphalia.
- These later events are narrative milestones. They do not automatically declare wars, change owners, spawn historically composed armies, or implement treaty clauses. Player choices and the game state can diverge from history, so the fixed chronology is a scaffold rather than a simulation.

## Historical assumptions and known gaps

The start precedes Frederick V's acceptance of the Bohemian crown in 1619. The chain places White Mountain around 1620, Christian IV's intervention in 1625, Sweden's intervention around 1630, French entry in 1635, and Westphalia in 1648. These are approximate timings. The sequence currently narrates events from the Bohemian perspective and needs country-specific responses, conditional branches and a genuinely negotiated peace.

The existing map reuses modern HOI4 state boundaries and province assignments. Names and borders therefore do not correspond to the seventeenth-century Empire. The small number of converted states also leaves modern-era countries and content elsewhere. The state files need a dedicated map/history pass before the campaign can represent Europe accurately.

The project still uses vanilla military equipment and many modern state definitions. There is no custom Pike-and-Shot technology tree, complete order of battle, or developed economy/war-finance system. HOI4's industrial and supply mechanics need deliberate adaptation before they can stand in for mercenary recruitment, sieges and fiscal strain.

## Loading

Enable the mod through the HOI4 launcher and select the 1618 bookmark. The descriptor targets HOI4 1.18.1; adjust it if the installed game version differs. This workspace has not been validated in the game executable, so inspect `error.log` after launch.

Recent country-specific additions include Swedish, Danish and French focus branches and a Polish-Lithuanian Commonwealth tag with Sigismund III Vasa as ruler. The Baltic context matters: Sweden remained engaged with the Commonwealth until the 1629 Truce of Altmark, mediated in part by France, before its 1630 German landing. France's 1631 Treaty of Bärwalde subsidised the Swedish war effort; France entered open war against Spain in 1635. Denmark's 1625 intervention arose from Christian IV's position as both king and imperial prince, and ended with Lübeck in 1629.

The Commonwealth tag is currently only a country definition and history entry; it has not yet been assigned a complete set of states, and is therefore not a finished playable country. Country-specific events and conditional diplomacy also remain future work.

## Country roster and dated decisions

The named major powers have country histories and country-specific openings. Dated decisions now provide milestone choices for Bohemia, the Habsburg Monarchy, Bavaria, the Palatinate, Denmark-Norway, Sweden, France, Spain, the Dutch Republic, Saxony, Brandenburg and the Commonwealth. Decisions are political abstractions using political power and stability; they do not represent exact historical budgets or force the historical result.

This roster is still incomplete against the intended campaign: Savoy, Hesse-Kassel, and additional imperial estates/leagues have not yet been added. The Commonwealth currently lacks owned states. All countries still need complete state assignments, leaders/advisors with dated succession, balanced period-specific research, and conditional event/focus branches. Do not treat the current campaign as fully playable until those are implemented and the game log is clean.

## Map assignment pass

Using the installed game's state definitions, the campaign now assigns playable land to the Polish-Lithuanian Commonwealth (Poland and Lithuania approximated through modern Polish/Lithuanian states), Savoy (Savoy and Piedmont), and Hesse-Kassel (represented by the modern Nassau state as a geographic proxy). Sweden receives Uusimaa, Denmark retains Jutland and Schleswig-Holstein, the Dutch retain Gelderland and Friesland, and Spain holds modern Flanders/Wallonia as a proxy for the Spanish Netherlands. Austria receives Upper Austria and Tyrol.

These are state-level approximations on a modern map, not reconstructed 1618 provincial borders. The full HRE remains represented by selected playable estates rather than an emperor-owned sovereign state; Spanish Netherlands is represented as Spanish territory. More imperial states and the precise 1618 ownership of Baltic/Livonian territories remain to be mapped and reviewed.
