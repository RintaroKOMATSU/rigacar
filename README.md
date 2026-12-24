> This fork of [digicreatures/rigacar](https://github.com/digicreatures/rigacar) (version 7.1) runs on **Blender 5.0 and later**.
> It was tested with Blender 5.0.1, 5.1.2, 5.2.6 and 5.3.0. For older versions of Blender, use the original addon.

Rigacar is a free addon for Blender. It is designed to fulfill the following goals:

* generate a complete rig as quickly as possible (actually few seconds) for standard car models
* provide tools to automate wheels animation
* allow efficient animation baking to be able to export animated models into real time renderers

Please read [full documentation](http://digicreatures.net/articles/rigacar.html) on my website.

You can also watch the series of videotutorials:

[![Rigacar Part 1](http://img.youtube.com/vi/D3XQxA_-TzY/0.jpg)](https://www.youtube.com/watch?v=D3XQxA_-TzY&list=PLH_mmrv8SfPFiEj93RJt3sBvHCnipI9qK "Rigacar videotutorials")

## Changes for Blender 5

* Armature layers and bone groups no longer exist. Widgets are sorted in the bone collections *Direction*, *Suspension*, *Wheel* and *GroundSensor* with the same colors as before. Technical bones are in hidden bone collections: *Deformation*, *Mechanism*, *Mechanism extension* and *Custom shapes*.
* Baking reads and writes F-Curves in the slot of the action assigned to the rig.
* Baking no longer relies on the operator `nla.bake`, which skips bones in hidden bone collections.
