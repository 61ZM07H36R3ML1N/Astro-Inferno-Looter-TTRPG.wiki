💀 Hostile Threat Management
The Hostile Threat Management module is the central control hub for the Overseer (Game Master). Astro Inferno removes the friction of tracking monster HP on scratchpad paper by fully networking the active encounter. When the Overseer deploys a threat, it instantly manifests on every player's mobile radar.

1. The Categorized Beastiary
The system is directly hardcoded to the Astro Inferno lore via the data/beastiary.js database. Instead of manually typing out stats during a chaotic session, the Overseer utilizes the deployment dropdown.

Faction Grouping: Threats are organized by their specific factions or categories (e.g., The Black Legion & Souls, The Void Terrors).

Auto-Population: Selecting a threat from the dropdown automatically pulls its base stats, including its Name and its Maximum HP, directly into the deployment staging area.

2. Manifesting the Threat
Once an entity is selected and staged, the Overseer clicks Manifest Threat.

This action executes a direct write to the Firebase database for the active Squad Lobby. In a fraction of a second, the threat is broadcasted to the network.

For the players, this triggers the Weapons Free Protocol. A red hostile tracking module will instantly inject itself into their Squad Tab UI, complete with a pulsing warning and a live, synchronized health bar.

3. Real-Time Damage Tracking (Networked HP)
Astro Inferno operates on a shared-state damage model. The Overseer does not need to manually subtract health when a player lands a hit.

When a player successfully rolls a Blackjack strike and uses their artillery buttons (1, 2, 5, or 10 DMG), the engine automatically deducts that value from the Hostile Threat's global HP pool. The red health bar dynamically chunks down on every device in the lobby simultaneously, and a localized push notification logs the exact strike to the combat feed (e.g., "💥 KESHAWN STRUCK SOULS FOR 5 DMG!").

4. Neutralizing the Threat
Once the Hostile Threat's HP reaches 0 (or the Overseer decides the entity flees the battlefield), the Overseer uses the Clear Threat command.

This instantly wipes the monster from the active network, hiding the Weapons Free module from the players' screens and plunging the network back into a neutral state—perfectly setting the stage for the Overseer to deploy a Drop Pod of Relic loot as a reward.

*** Next Up: [Target Acquisition Grid](Talent Acquisition Grid) - Learn how the Overseer monitors player vitals and executes direct retaliation strikes against the squad.