# PhantomWare · Weapon Mods

[One-line loader](Loader.lua) · [Current loadstring](PhantomWare-loadstring.lua) · [Original version](https://github.com/Kyle-T2804/PhantomWare/blob/273966d9251a630ffecc200fac2114267117aaa4/PhantomWare-loadstring.lua)

## One-line loader

This line fetches the script from the public `main` branch when you run it. It needs no manual file download or GitHub token.

```lua
assert(loadstring(game:HttpGet("https://raw.githubusercontent.com/Kyle-T2804/PhantomWare/main/PhantomWare-loadstring.lua?t="..os.time())))()
```

The loader requires `game:HttpGet` and `loadstring`. The timestamp helps avoid cached responses. The script runs once per session, so start a fresh session to pick up changes if it is already running. The script may still write local settings and cache files.

## Weapon controls

Open **Miscellaneous → Weapon Mods** and select **•••** beside a control. **Reset fine tuning** affects only the current panel. **Restore all recoil** also resets the shared axes, weapon kick, camera and recoil master. **Restore all spread** resets spread and choke without changing recoil.

## Recoil and spread

The sliders show how much remains. **100%** keeps the original amount and **0%** turns it off. Each panel previews the combined percentages for hip fire and aiming (ADS). These previews show the requested settings. They do not measure the result of a shot.

| Panel | What it controls |
| --- | --- |
| Recoil | Shared X, Y and Z factors, plus separate hip-fire and ADS amounts. |
| Weapon kick | Additional axis factors for identifiable translation or kick inputs. |
| Camera | Additional axis factors for identifiable camera inputs. Pitch, yaw and roll use the input's local coordinate convention. |
| Spread | Hip-fire and ADS widths, pellet choke and variable choke. The preview lists width, choke and variable choke in that order. |

The percentages multiply. At 80% overall recoil, 50% ADS and 50% shared X, the aiming X setting is 20%. With camera X at 50% too, the requested camera X setting is 10%. A zero master masks every adjustment underneath it.

### Reading input status

The labels summarize inputs observed for the current weapon during this session. **Waiting** means the panel has no sample yet. **Input seen** means a compatible value reached the script. **Scalar only** means the recoil callback ran without an identifiable axis value. **No input** means the script has seen recoil but no separate value for that control. The spread panel also shows which of the hip, ADS and choke inputs it observed. These indicators stay local.

Independent axes require a vector, transform or a change in a recognized spring. If a weapon only supplies one number, there is no reliable way to split that number into separate camera and weapon motion. Spread can use supported width values or a local spread spring when available. The crosshair display is separate.

## Other controls

| Panel | What changes |
| --- | --- |
| Automatic Gun and Instant Bullet | Select hip fire and aiming separately for each option. |
| Fire Rate Changer | Choose a separate multiplier while aiming and an optional RPM ceiling. Zero leaves the ceiling off. This affects standard firearm handling. The separate RageBot timer is unchanged. |
| No Weapon Weight | Set minimum walking speed and an aiming speed floor. Turn off Ignore ADS to see the aiming floor. |
| Adjust Weapon Sway and Adjust Walk Sway | Set the motion remaining for hip fire and aiming independently. |
| Adjust Scope Sway | Set the remaining scope movement. |
| Equip / Unequip Time | Set separate fractions of the original durations. |
| Adjust Aim Time | Set separate times for aiming in, aiming out, zooming in and zooming out. Zero selects the original instant setting. |
| Instant Reload | Choose empty and partly loaded magazines independently. |
| Uncookable Grenade and Custom Grenade Fuse | Choose whether to reset an expired fuse. Impact mode also offers arming distance and delay after impact. |
| Custom Muzzle Flash | Adjust tint strength and aiming size. Hide the flash separately in hip fire or while aiming. |

The new controls use the existing configuration system. Loading an older full profile resets missing fine-tuning fields to their original defaults.

## Dependencies and verification

The loader follows changes to this repository's [script](PhantomWare-loadstring.lua). The script loads the upstream [UI](https://github.com/codernikola/PhantomWare/blob/ecbbb1f932edf133d79d48833c11e433956d1319/src/PhantomForces/src/libs/UI.luau) and [drawing library](https://github.com/codernikola/PhantomWare/blob/ecbbb1f932edf133d79d48833c11e433956d1319/src/PhantomForces/src/libs/ImDrawing.luau) at a fixed revision. Both URLs must remain available.

The wrapper and inner source compiled with Luau 0.751. Offline tests covered the menu, saved profiles, resets, nested spread calculations and separate spring inputs with simulated objects. The new controls still need verification in the live game.
