# Terrain
Each of the following classes implement the Terrain interface:
* [DuneTerrain](https://github.com/josh-stevens/dune2themaker4j/wiki/Classes:-5-~-DuneTerrain)
    * [ConcreteSlab](https://github.com/josh-stevens/dune2themaker4j/wiki/Terrains:-1-~-ConcreteSlab)
    * Mountain
    * Rock
    * Sand
    * SandHill
    * Spice
    * SpiceHill
* EmptyTerrain

## Fields/Methods
    Image getTileImage();

    Terrain setFacing(MapEditor.TerrainFacing terrainFacing);

    boolean isSame(Terrain terrain);

    int getTerrainType();

    MapEditor.TerrainFacing getTerrainFacing();

    boolean isPassable(Entity entity);