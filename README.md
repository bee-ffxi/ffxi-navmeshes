# FFXI navmeshes

Navigation meshes for 280 Final Fantasy XI zones.

These are built by simulating the game client's own movement code against each zone's collision data: a place is on the mesh because the simulation could walk there. Ledges you can only drop from are one-way links, and invisible barriers are respected; these are not _always_ accurate, but are accurate somewhat often.

If you find any issues with the navemeshes, open an issue and describe precisely what the issue is. 

## What is in it

| File | What it is |
|---|---|
| `<ZoneName>.nav` | The navmesh of a zone. 280 files, about 2 GB in all |

## How good they are

Each mesh was tested with long random trips in a simulation environment. I will not be providing statistics or details about the simulation. They're optimized for accuracy in the context of the game's geometry, rather than pragmatic mob pathing.

Generally, in the simulation context, performance was better than the navmeshes included on LSB's repo.

## File format

The `.nav` files are Detour tile meshes in the usual `MSET` version 1 container, with 32-bit polygon references. A point
at `(x, y, z)` in server coordinates is stored as `(x, -y, -z)`.

## How they were made

The meshes were built with a separate tool that is not in this repository. For each zone it:

1. Reads the zone's collision triangles from the game's files.
2. Starts from places known to be walkable and tries moves in every direction, using a port of the client's movement
   code, until it has found every position that can be reached.
3. Turns those positions into a mesh, and one-way moves and drops into links.
4. Tests the result with the random trips.
