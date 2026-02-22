The Blackjack Engine is the mathematical core of the Astro Inferno VTT. It is an automated, real-time d20 "Roll-Under" system designed to process complex loadout calculations instantly. By offloading the math to the application, the squad can focus on tactics and roleplay without halting the session to calculate modifiers.

1. The Core Mechanic: d20 Roll-Under
Astro Inferno operates on a d20 roll-under system. To succeed at any check or attack, a unit must roll a 20-sided die and land on or below their Total Target Number.

Success: Rolling equal to or lower than the Target Number.

Failure: Rolling higher than the Target Number (but lower than 20).

Catastrophic Failure: Rolling a Natural 20 (See Jams & Misfires below).

2. Calculating the Target Number
When a player clicks a skill (e.g., Maneuver, Stealth, Ritual) or attempts to fire a weapon, the Blackjack Engine intercepts the request and calculates the exact success window based on three layers of telemetry:

Layer A: The Base Unit

The engine calculates the unit's innate capability by combining their Form, Destiny, and any permanent Upgrades purchased with XP.

Layer B: Armor Skill Scaling (The Dictionary)

The engine actively scans the player's equipped loadout. If the unit is wearing specialized gear (e.g., the Ghost Gravity Armor of Baldir), the engine reads the embedded stat dictionary. If the armor grants a maneuver: 5 bonus, the engine automatically injects a +5 into their target number, widening their success window.

Layer C: Weapon Accuracy (att)

For combat strikes, the procedural generation engine assigns an att (Attack/Accuracy) stat based on the weapon's Tier, Archetype, and Suffix. A high-tier weapon might grant a +3 att bonus, which is directly added to the Base Target.

Formula:
Base Unit Stats + Active Armor Bonuses + Weapon Accuracy = Total Target Number

3. Critical Success (Hot Streaks)
In standard combat, rolling a Natural 1 is a Critical Success, triggering a Hot Streak. However, the Blackjack Engine dynamically expands this critical window based on the Rarity and Prefix of the weapon equipped in the active loadout:

Standard Weaponry: Crit Window is 1. (Must roll a Nat 1).

Ancient Prefix: Expands the window by +2. Crit Window is now 1 - 3.

Void-Forged Prefix: Expands the window by +4. Crit Window is now 1 - 5.

When a Hot Streak is triggered, the engine bypasses standard damage, applies critical effects, and blasts a high-priority push notification to the squad's combat log.

4. Catastrophic Failure (Jams & Misfires)
Because Astro Inferno utilizes a roll-under system, the highest possible number is the worst possible outcome.

Rolling a Natural 20 instantly triggers a Catastrophic Failure.
When the engine detects a 20, the attack immediately fails. The system automatically triggers a Weapon JAM, seizing the firearm and broadcasting a fatal error (e.g., ⚠ CATASTROPHIC MISFIRE) directly to the network. The weapon cannot be fired again until the jam is cleared or the unit is forced to reload/recharge their active battery.