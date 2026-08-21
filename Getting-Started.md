# Getting Started

## Install

1. Download `Andys_Automatic_Doors_0.1.1.mcaddon` from the official GitHub release or CurseForge page.
2. Open it with Minecraft Bedrock and wait for both packs to import.
3. Create or edit the world where you want automatic entrances.
4. Activate **Andy's Automatic Doors [BP]** under Behavior Packs. The linked **[RP]** activates with it.
5. Enter the world.

Back up an important world before updating an add-on. To use it on console, import it on Windows or mobile, upload the prepared world to a Realm, then join from the console.

## Configure an entrance

1. Rename a vanilla stick exactly `DoorControl` in an anvil.
2. Crouch and use it on an individual vanilla door, fence gate, or trapdoor.
3. Turn on **Proximity** in the form.

The add-on changes no entrance until it is explicitly configured. For a single door, use DoorControl while standing at either physical door face. This calibrates the actual front/rear approach axis and prevents side activation.

Operators can crouch and use a stick named `AdminDoorControl`, or run `/scriptevent andyautodoors:admin settings`, to open the global enable setting.
