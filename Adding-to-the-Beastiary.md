🦇 Adding to the Beastiary
The Beastiary is the hardcoded database of Hostile Threats available to the Overseer. To maximize performance and reduce unnecessary read requests to Firebase, monster base stats are stored locally within the application's source code.

When you want to introduce a new faction or a specific boss to your campaign, you must manually inject them into the data structure.

1. The File Location
All monster data is located in a single array exported from your data directory (e.g., src/data/beastiary.js).

The Overseer's deployment dropdown automatically maps over this exact file. If a creature is not in this array, the Game Master cannot deploy it to the network.

2. The Data Blueprint (Nested Categories)
The Beastiary array is strictly organized by Categories (Factions) to keep the Overseer's UI clean. Every category contains a threats array holding the actual monsters.

Here is the exact syntax required to add a new category and threat to the engine:

JavaScript
export const beastiary = [
  {
    category: "The Black Legion & Souls",
    threats: [
      { 
        id: "m_souls", 
        name: "Souls", 
        hp: 20, 
        maxHp: 20, 
        segments: 2,
        description: "Often led by their inner demons, most souls flee if confronted or in the face of serious resistance. Armed with pickaxes, shovels, or other mundane weapons, they can be a handful if they outnumber their opponents." 
      }
    ]
  },
  // Add new Categories here...
];
3. Defining the Threat Parameters
When building a new entity inside a threats array, you must include the following key-value pairs for the engine to read it correctly:

id: A unique string identifier (e.g., "boss_void_horror"). This is used under the hood for React rendering.

name: The display name of the creature. Crucial: This exact string is what broadcasts to the players' Squad Radar and the combat log.

maxHp & hp: The entity's starting health pool. The Overseer's deployment module pulls this exact integer to build the shared network health bar. Both must be included and should match initially.

segments: (Optional) Used for tracking phased boss fights or armor plating.

description: The GM-facing lore and tactical behavior. This helps the Overseer remember how the creature acts in combat without opening a rulebook.

4. Live Deployment
Because Astro Inferno runs on Vite, adding a new threat is instantaneous.

Once you save the beastiary.js file, the Hot Module Replacement (HMR) will automatically rebuild the Overseer's deployment dropdown. The new faction will generate its own neon <optgroup> header, and the new threat will be armed and ready to drop onto the squad's radar.