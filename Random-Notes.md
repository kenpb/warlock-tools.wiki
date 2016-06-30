Random notes
------------

* Naming the mods in the style of "dXXX.pack", where XXX is a number,
  seems to be important for the game to actually load the mod.

* The number XXX in "dXXX.pack" seems to have to do with .pack load
  order, so to have the mod override existing .pack files XXX must be
  the highest.

* Stacking several mods is so far untested.

* A mod that *changes* some existing game content file must be
  included in its entirety in the mod, i.e. the modded file (e.g.
  units.binary) can not only list the modified entries (e.g. the
  new/modified units), but must also include all unchanged data if you
  wish it to still be included in the game.

* Because of the above point, distributing such mods may infringe on
  the intellectual property of Ino-Co/Paradox. You have been warned!

* Side-stepping the above potential legal issue has a technical
  solution: instead of distributing complete .pack files that contain
  Ino-Co/Paradox's intellectual property, we could distribute only the
  steps necessary to re-create the modded .pack file from the original
  .pack files by automating steps 1-8 in the HOWTO. An additional tool
  for this must be written if this turns out to me necessary.