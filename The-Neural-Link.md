In this lore of Astro Inferno, squads communicate via a tactical Neural Link. In the codebase, this link is powered by Firebase Cloud Firestore. The VTT is a fully reactive, real-time application; players and the Overseer never need to refresh their browsers to see updated health, new loot, or combat rolls.

1. The Lobby Architecture (squads Collection)
When a unit generates a 6-character SQUAD CODE and establishes a link, they are joining a specific document within the squads Firestore collection.

This document serves as the master state for the lobby. It contains:

encounter: The currently active Hostile Threat deployed by the Overseer (including its max and current HP).

partyLoot: The active Procedural Drop Pod array.

combatLog: An array of timestamped broadcast messages.

All connected clients attach an onSnapshot listener to this specific document. When the Overseer alters the encounter or triggers a drop pod, Firebase pushes the updated JSON to all clients simultaneously, triggering an instant React re-render.

2. Live Telemetry (squadRoster)
To populate the Target Acquisition Grid and the Squad Radar, the engine actively queries the characters collection.

When a player joins a squad, their local React state pushes their characterId and active currentVitals to the database, tagged with the active squadId. Every client in the lobby listens for changes to any character matching that squadId. This is how the Overseer can see a player's Life bar drop the exact millisecond they take damage.

3. Bidirectional Combat State (The Override)
The most complex part of the Neural Link is managing who has authority over a character's health. Astro Inferno handles this via a Local Override Hook.

The Overseer Strikes: The GM clicks the "-5 Life" button on the Target Grid. The app writes the new vital math directly to the player's document in Firestore.

The Intercept: The player's local device, listening to the squadRoster, detects that their server-side HP no longer matches their local React state.

The Override: A useEffect hook forcefully overwrites the player's local character.currentVitals with the server's authoritative numbers, forcing the player's UI to update and visually chunk down their health bar.

4. The Broadcast Engine (Combat Log)
The Combat Log is a shared array attached to the squad document. Instead of building a complex WebRTC chat system, Astro Inferno uses a simple event broadcasting function.

Whenever a critical action occurs (a Blackjack roll, a Relic being claimed, a weapon Jamming), the local client pushes a formatted string to the combatLog array. The log is stylized using CSS based on the event's severity (e.g., Cyan for logistics, Red for trauma, Yellow for warnings), ensuring the whole lobby feels the impact of every action.