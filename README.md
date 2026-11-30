# HOI4 Thirty Years' War

A Hearts of Iron IV campaign prototype beginning on 23 May 1618. It reuses the installed game's province map and current state boundaries to represent the principal powers and selected imperial estates.

## Playable roster in this build

Bohemia (BOH), Habsburg Monarchy (HAB), Bavaria (BAV), Palatinate (TPL), Sweden (TSW), Denmark-Norway (TDN), France (TFR), Spanish Monarchy (TSP), Dutch Republic (DUT), Saxony (TSX), Brandenburg (TBR), Polish-Lithuanian Commonwealth (PLC), Savoy (SAV), and Hesse-Kassel (THK). Each has country history, a 1618 order of battle and a country-specific focus tree. The map pass transfers states to these tags and adds matching cores.

## Systems implemented

- Dated political decisions for the main interventions and settlements, including Altmark, Lübeck, Bärwalde, the French declaration of war, and the Mantuan succession crisis.
- A chronological event chain for the Bohemian revolt and the Danish, Swedish, French and Westphalian phases. The White Mountain branch checks who controls Bohemia.
- Historical leader successions scheduled from the 1618 start for the main powers, including Gustavus Adolphus/Christina, the Vasa kings, the French and Danish successions, the Spanish crown, Savoy, Hesse-Kassel and the Habsburg emperors.
- Initial pike-and-shot formations built from infantry and cavalry battalions, plus a small research layer for firearms drill, Swedish brigade tactics, siege artillery and fortification.
- National spirits abstract dynastic ties, estate privileges, fiscal strain and military reforms.

These systems are playable abstractions. The decisions do not reproduce historical budgets, all treaties are not enforced, and the event chain does not force the historical result if the player changes control of the map.

## Map and historical limits

The campaign uses modern state borders, not reconstructed seventeenth-century provinces. Poland-Lithuania is approximated with current Polish and Lithuanian states; Hesse-Kassel uses the current Hessen/Nassau state; Savoy uses Savoy and Piedmont. Spain controls the Spanish Netherlands states in this scenario, while the Dutch Republic retains the northern provinces. Denmark-Norway includes Norway. Several smaller imperial estates remain grouped under modern country tags, so the Holy Roman Empire's constitutional structure and the Catholic League are represented only in part.

The base game still contains modern equipment and research categories. Most post-1918 technologies are far ahead of the campaign date, while the custom Pike-and-Shot technologies provide a small period layer. Factories, supply, manpower and combat are still HOI4 abstractions and need in-game balancing. There is no full advisor roster, no complete prince-by-prince map, and no negotiated Westphalia peace conference yet.

## Starting the campaign

Enable only this total-conversion mod. It replaces the vanilla bookmark list with **The Bohemian Revolt (23 May 1618)** and sets the engine campaign period to 23 May 1618–1 January 1650. The descriptor targets HOI4 1.20.x, including the 1.20.1 game build in the supplied crash report. Review `error.log` after launch.

The 30 November crash reports list only this mod as active and stop during history initialization, before the front end appears. The campaign now starts at 1618. A compatibility override for the base game's Iraq history omits a character flag tied to the optional Graveyard of Empires DLC, which was reported as an unknown effect on the tested DLC set. Missing modern vehicle entities/textures are unused by the 1618 scenario.
