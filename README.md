# PhantomWare · Weapon Mods

[One-line loader](Loader.lua) · [Current loadstring](PhantomWare-loadstring.lua) · [Original version](https://github.com/Kyle-T2804/PhantomWare/blob/273966d9251a630ffecc200fac2114267117aaa4/PhantomWare-loadstring.lua)

## Private local loader

Place the current file at `PhantomWare/PhantomWare-loadstring.lua` inside the folder accessible to `readfile`. The following line loads that copy.

```lua
assert(loadstring(readfile("PhantomWare/PhantomWare-loadstring.lua")))()
```

The loader needs `readfile` and `loadstring`. It has no GitHub credentials and uses the version on disk. To update it, replace the local copy with the new file from this private repository. The two external libraries listed below still need internet access.

## Weapon controls

Open **Miscellaneous → Weapon Mods** and select **•••** beside a control. The two main sliders set overall recoil and spread. Each panel has a **Reset fine tuning** button. It resets only the new controls in that panel, leaving the master slider and original toggles alone.

## Recoil and spread

The sliders show how much of the original value remains. A value of **100%** keeps the original amount and **0%** removes it. The master, firing position and axis percentages multiply together. For example, with **Overall recoil** at 80%, **Aiming** at 50% and **X axis** at 50%, the X component while aiming is 20% of its original value. Setting the master to zero makes every axis zero.

X, Y and Z follow the input coordinates of the recoil spring. The game can use different conventions for rotation and translation. Unsupported input shapes retain master and hip-fire or aiming adjustments only. Spread uses the game's scalar spread and choke values.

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

This private repository contains the wrapper. The script still loads the upstream [UI](https://github.com/codernikola/PhantomWare/blob/ecbbb1f932edf133d79d48833c11e433956d1319/src/PhantomForces/src/libs/UI.luau) and [drawing library](https://github.com/codernikola/PhantomWare/blob/ecbbb1f932edf133d79d48833c11e433956d1319/src/PhantomForces/src/libs/ImDrawing.luau) at a fixed revision. Both URLs must remain available. GitHub requires authentication for this private file. Keep access tokens out of the script.

The wrapper and inner source compiled with Luau 0.751. Offline tests covered control registration, profile loading, resets and weapon calculations with simulated game objects. In-game behavior and the live recoil coordinate mapping remain unverified.
