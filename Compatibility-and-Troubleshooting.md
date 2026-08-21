# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock 26.30 or newer
- Standard graphics and Vibrant Visuals
- Single-player, multiplayer, Realms, and supported Bedrock servers
- Overworld, Nether, and End
- No cheats, commands, experiments, or required companion add-on
- Individual vanilla doors, trapdoors, and fence gates

Keep the linked Behavior Pack and Resource Pack at the same version. Third-party custom entrance blocks are not promised for this release.

## Troubleshooting

**The entrance does not open:** Confirm Proximity is enabled for that exact entrance with a crouch-used `DoorControl` stick, and that the global automatic-door setting is enabled.

**A door opens from the side:** Reconfigure it with DoorControl while standing at either physical door face. Version 0.1.1 stores the actual front/rear axis during configuration.

**A gate or door does not close:** Check whether redstone is powering it; powered entrances intentionally stay open.

**A locked entrance does not open:** Confirm Andy's Locks & Keys 0.11.3+ is active and the player has normal permission—owner, correct held key, group/shared access, or public access.

**I cannot open global settings:** `AdminDoorControl` and the script event require operator permission.
