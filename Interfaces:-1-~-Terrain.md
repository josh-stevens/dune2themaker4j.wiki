# Terrain
Each of the following classes implement the Terrain interface:
* DuneTerrain
    * ConcreteSlab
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