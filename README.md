![Portal Machine Kit: the portal open between two Tesla Coils](.github/images/banner.jpg)

# People Playground Portal Machine Kit

A People Playground contraption for the Tesla Coil portal machine that unlocks the **Uncharted Territory** achievement ("Travel through the portal"). It gives you the fiddly part ready-made: four Immobility Fields and two Generators, frozen in place, wired and switched on. You add the two Tesla Coils.

- **Steam Workshop:** [Portal Machine Kit (Uncharted Territory)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843796186)
- **Built with:** [modwright](https://github.com/m4bwav/modwright), a plugin for modding PC games safely (backups, loader checks, Workshop prep).

The design is not mine. It is a rebuild of the machine in ["How to get Uncharted Territory in People Playground"](https://www.youtube.com/watch?v=9nWcACGwHMs) by snokemp. All credit for the design goes to them.

## Why the coils aren't included

The game breaks any Tesla Coil that comes from a saved contraption, a copy-paste, a flip or a duplicate. It still sparks, but it can never open the portal. Coils spawned fresh from the Machinery tab work, so the kit leaves them out.

## Install

New to this? Start with [Getting started](https://github.com/m4bwav/people-playground-portal-kit/wiki/Getting-Started).

You need [People Playground](https://github.com/m4bwav/people-playground-portal-kit/wiki/Install-People-Playground) 1.28 or later, on Steam (Windows).

Subscribe on the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3843796186), or copy the [`contraption/portal machine kit`](contraption/portal%20machine%20kit) folder into `People Playground/Contraptions/` in the game's install folder. It appears in the catalog's floppy-disk (contraptions) tab.

Saved in game version 1.28.

## Build it

1. Spawn the kit **high up**, well above the floor. Spawned low, its frozen Generators end up stuck inside the ground.
2. Spawn a Tesla Coil from Machinery **out in the open**. Hold it and press D (or A) until it lies flat with the mesh tip pointing right.
3. Slide it in from the left, under the left pair of fields, so the base sits inside both pink field bubbles. The fields freeze anything inside their bubbles: if the coil goes in crooked, it stays crooked. Keep it level.
4. Do the same on the right with the tip pointing left. Leave about one and a half coil lengths between the two mesh tips, at the same height.
5. Pin each coil to the background at two points (Pin tool).
6. Wire each Generator to its coil with the plain cyan Wire (copper wires can snap).
7. Activate both coils (hover, press F) and make sure time is running at 100%.

Within about fifteen seconds a glowing ball grows between the tips and the portal opens. Send a person through it.

![The portal open](images/portal-open.jpg)

## If it doesn't work

More checks, including a kit that does not show up in the game, are on the wiki's [Troubleshooting](https://github.com/m4bwav/people-playground-portal-kit/wiki/Troubleshooting) page.

| What you see | Likely cause |
|---|---|
| Nothing happens | The game is paused or the time slider is at 0%. |
| Only one coil sparks | That side's Generator is not wired to its coil, or the coil is not activated. |
| Both coils spark, no ball | A coil is tilted or the tips are not at the same height. Even about 10° was enough to stop it. Delete that coil and place a fresh, level one. |
| Second coil never works | It was copied or pasted. Spawn a fresh coil from the menu. |
| Ball forms, then vanishes | The coils were pushed apart. Pin them. |

## Tested

On 2026-11-21, in version 1.28, I built it from the Workshop download on the Humongous map. The portal opened, a person went through, the game moved to the hidden Uncharted map and the achievement unlocked. It also opened the portal on the Default map; going through from the Default map was not tested.

![Uncharted territory unlocked](images/achievement.jpg)

![The Uncharted map](images/uncharted-map.jpg)

## License

The contraption files and this README are MIT licensed (see [LICENSE](LICENSE)). People Playground belongs to Studio Minus; the machine's design belongs to snokemp.
