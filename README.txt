Your own scenarios
==================

Put your simulation files here: the launcher lists each .json file in this folder
that is a simulation (it names a "sector"), under MY SCENARIOS.

A scenario can also be a folder, as the game keeps its own: scenarios\<Name>\simulation.json
with the files it uses beside it, and the four files every scenario shares in shared\
(cops.json, aircraft.json, airlines.json, pronunciations.json). The launcher lists it by
the folder's name. To share a scenario, send its folder and shared\: whoever gets them puts
both here, as scenarios\<Name> and shared.

They use the game's format, the same as the scenarios it ships with: simulation.json
names the sector, procedures, traffic and the other files, by paths relative to the
simulation file (subfolders are fine). Every file a scenario uses must be here, in its
folder or in shared\: it cannot use the default scenarios' files.

When a scenario has mistakes, the game lists them when you play it.
