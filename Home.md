🌌 Astro Inferno: Official Wiki
Welcome to the documentation for Astro Inferno, a custom-built, real-time Virtual Tabletop (VTT) engineered for high-stakes, fast-paced d20 combat. Built specifically to power campaigns within The H.A.V.E.N. community, this engine automates the friction of traditional tabletop gaming so the Game Master and the players can focus purely on the narrative and the carnage.

Use the directory below to navigate the core mechanics, the GM tools, and the technical architecture.

📖 Directory
I. The Core Systems (Mechanics & Math)

[The Blackjack Engine](https://www.google.com/search?q=wiki/blackjack-engine): The native d20 roll-under math system. Covers base target calculations, critical success/fail windows, weapon scaling (att stats), and armor skill bonuses.

[The Procedural Armory](https://www.google.com/search?q=wiki/procedural-armory): How the loot generation works. Breaks down the billions of combinations across The Three Great Powers (Genesis Machine, Satanic Court, The Ancients).

[Resource Scarcity](https://www.google.com/search?q=wiki/resource-scarcity): The mechanics of Ammo Logic, including Genesis Batteries, Blood Aether, and what happens when a weapon runs dry or Jams.

II. The Overseer Manual (Game Master Guide)

[Hostile Threat Management](https://www.google.com/search?q=wiki/hostile-threats): How to deploy categorized creatures from the Beastiary, manage shared health pools, and execute clear commands.

[Target Acquisition Grid](https://www.google.com/search?q=wiki/target-grid): A guide to monitoring live squad vitals (Life, Sanity, Aura) and executing direct network strikes against specific units.

[Logistics & Drop Pods](https://www.google.com/search?q=wiki/logistics): How to manually trigger high-tier Relic drops or scatter ground loot for the squad to fight over.

III. The Infantry Manual (Player Guide)

[The Squad Radar](https://www.google.com/search?q=wiki/squad-radar): How to read the active network link, monitor teammate vitals, and track incoming Boss threats.

[Weapons Free Protocol](https://www.google.com/search?q=wiki/weapons-free): How to execute damage strikes against active Bosses after a confirmed Blackjack success.

[Loadout Management](https://www.google.com/search?q=wiki/loadouts): Equipping Drop Pod gear and understanding how active armor affects your base skill checks.

IV. Technical Architecture (Developer Documentation)

[The Neural Link (Firebase)](https://www.google.com/search?q=wiki/neural-link): An overview of the Firestore real-time sync, squadRoster listeners, and how damage is broadcasted across the network.

[Tech Stack & Deployment](https://www.google.com/search?q=wiki/tech-stack): Built on React, Vite 6, and Tailwind CSS. Includes local environment setup and database schema rules.

[Adding to the Beastiary](https://www.google.com/search?q=wiki/beastiary-data): The exact JSON/Object formatting required to add new monsters and categories to the hardcoded data/beastiary.js file.

🛠️ Quick Start for Developers
If you are looking to contribute to the codebase or run a local instance of the Astro Inferno VTT:

Review our CODE_OF_CONDUCT.md and SECURITY.md.

Follow the setup instructions in the CONTRIBUTING.md file located in the root repository.

Ensure your local .env contains the proper Firebase configuration keys before running npm run dev.