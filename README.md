# [Download for Windows here!](https://github.com/FIWDIL/chain-of-command-community-restoration/releases/latest/download/CoC-Restored-Windows.zip)
Extract the entire ZIP, then open **CoC Restored+.exe**.

## Restoration

First and foremost, this game is a restored version of a copy-written game by defunct game studio 2AM Games. The source files were grabbed from an archived website. This is a partial re-implementation around the recovered engine, maps, sounds and artwork. Combat, movement, visibility, computer tactics and multiplayer service behavior have been newly implemented; much of that behavior is approximate rather than verified against the original. Persistent ranks and the original online service are not available.

The MIT license applies only to the newly written restoration code. Original game files remain separately copyrighted. This is a community restoration, not an official 2AM service. I welcome any missing original source files or data, and I will happily add to the files here for all to enjoy.

FIWDIL LLC, dba Cryptid Softworks makes no claim of ownership for any part of these files, including where additional code/files were created by Cryptid Softworks. This is an open-source, free download for a small community that fondly remembers the game and wants to continue to enjoy it without needing a master server or gatekeeper. You can [join the Cryptid community](https://discord.gg/9ex7M7VK3s) or [reach out to us directly](mailto:info@cryptidsoftworks.com).

## Play against the computer

Choose **Offline vs CPU**, select a map, fire teams per side and weapons, then click **Start match**. Each player controls four soldiers; CPU fire teams fill the other places. The map list includes 162 map and mission combinations.

### Historical missions

The **Map** menu keeps the original 153 choices and adds nine Chain-HQ variants. Look for **(Chain-HQ 2006)** on CNTRATK M2, FRONT, fmft, both hldlne missions, both nartsrn missions and wik. A separate **wik (Chain-HQ 2011)** uses the later terrain update. The years identify the archived editions. For multiplayer, use the same mission pack on every computer.

The added files live in `game/models/oin/ChainHQ`. They preserve the map and scenario pairings in the [2006 setup](https://web.archive.org/web/20060206083848/http://chain-hq.com/download.php) and [2011 map update](https://web.archive.org/web/20121210030546/http://www.chain-hq.com:80/download.php). The variants use the restoration's existing equipment and scoring rules.

## Play with friends

Choose **Host**, set up the match and click **Open lobby**. Share the displayed address, ports and room password. Friends choose **Join**, enter those details and click **Join lobby**. Choose sides and equipment before the host starts the match.

The default ports are TCP 1851 for the lobby and TCP 1850 for the game. Internet play may need router forwarding or a VPN. There is no public matchmaking service. Use a room-only password because connections are not encrypted.

Completed matches are saved on the host computer and can be reviewed with **Match history**. These are local results, not recovered accounts or original promotion records.

## If anyone has the following data or files, let me know!

The aim is to restore Chain of Command as completely and as close to the original as feasible. Some approximations were gleaned from limited public sources, including surviving community pages, screenshots and gameplay videos, alongside the recovered client data. Those sources do not establish every formula: undocumented numbers and some behavior remain restoration choices. Exact original files and rules would be preferable to approximations.

The most useful contributions would be:

- **`zamCocSc_client.dll`**: the missing game-specific client module, matching symbols, source code, or an installer that contains it.
- **The original server**: source code, server executables, configuration files, database schemas and protocol documentation. The gameplay server and original online service were not recovered.
- **Scoring and promotion rules**: kill/injury points, mission rewards, point distribution through commanders, rank thresholds, penalties after death or retreat, and any persistent player/regiment progression rules. Rank names and some client fields survive, but the complete formulas do not.
- **Command and weapon-assignment rules**: commander selection and succession, rank restrictions, subordinate visibility, special-weapon stockpiles by player count or mission, and who could assign equipment to whom.
- **Combat and movement details**: original accuracy, weapon timing and ammunition rules; stress and injury behavior; wall edges, windows, corner-peeking, grenade trajectories and visibility calculations.
- **Missing graphics**: the original composite image definitions for `icor`, `qcor` and `wh09`. Individual bitmap frames survive in the installed archives. The maps `hse`, `nagrsch`, `pst` and `rts` currently need substitutions. Original smoke-specific artwork and animation definitions would also help.
- **Complete maps and scenarios**: original mission configurations, spawn points, objectives, timing, ammunition and weapon-cache quantities, plus any missing map variants.
- **Original manuals and recordings**: help files, training manuals, screenshots or videos showing the command controls, assignment screens, debriefing, chat and lobby. Full installations from different periods would help distinguish original behavior from later community changes.

Reports can be opened in [GitHub Issues](https://github.com/FIWDIL/chain-of-command-community-restoration/issues), or you can send direct via email or via Discord (links above).


