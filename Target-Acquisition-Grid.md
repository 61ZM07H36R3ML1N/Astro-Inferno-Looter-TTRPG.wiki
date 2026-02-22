🎯 Target Acquisition Grid
While the players use their radar to track the Hostile Threat, the Overseer utilizes the Target Acquisition Grid to monitor the squad. Astro Inferno is designed to be lethal, and the Overseer needs real-time visibility into the exact physical and mental state of every unit in the lobby to balance the carnage.

1. Live Telemetry Monitoring
The moment a player links their device to the active Squad ID, their vitals are broadcast directly to the Overseer's dashboard. The grid displays a live, updating roster of every connected unit, featuring:

Unit Identification: The player's assigned Name, Rank, and chosen Form.

The Three Vitals: Live trackers for Life (Physical Health), Sanity (Mental Stability), and Aura (Spiritual Defense).

Dynamic Capacity: The grid automatically reads the player's maximum vital limits (which can scale based on their equipped loadout and base stats) and displays their current pool as a percentage-based progress bar.

2. Direct Network Strikes (Overseer Artillery)
In traditional TTRPGs, the GM tells a player to take damage, and the player has to manually erase and rewrite their HP on a paper sheet. Astro Inferno automates the trauma.

Located directly beneath every player's vitals on the Overseer dashboard are the Direct Strike Controls. If a Hostile Threat successfully attacks a unit, or a trap is triggered, the Overseer can instantly click the corresponding damage button (e.g., -1, -2, -5) for the specific vital (Life, Sanity, or Aura).

3. Real-Time Synchronization
The Target Acquisition Grid is not just a visual reference; it has write-access to the player's character sheet.

When the Overseer executes a strike against a player:

The Database Writes: The Firebase engine instantly updates that specific unit's vitals on the server.

The Local Override: A network listener on the player's device detects the change. If the server says the player has 8 Life, but their local phone screen says 10, the engine forcefully overwrites their local state.

The Visual Feedback: The player's screen flashes, their health bar chunks down automatically, and the combat log broadcasts the trauma to the rest of the lobby (e.g., "⚠ KESHAWN TOOK 5 DMG TO LIFE!").

4. Healing and Restoration
The grid also functions as a triage center. The Overseer has access to positive modifier buttons (+1, +2, +5) allowing them to instantly patch up players who utilize med-stims, rest at a safe zone, or receive a healing buff from a teammate.