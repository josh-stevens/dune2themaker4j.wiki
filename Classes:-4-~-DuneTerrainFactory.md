# DuneTerrainFactory
Used to instantiate various objects that implement the [Terrain](https://github.com/josh-stevens/dune2themaker4j/wiki/Interfaces:-1-~-Terrain) interface.

## Fields
    private final Theme theme;

## DuneTerrainFactory() constructor
    public DuneTerrainFactory(Theme theme) {
        this.theme = theme;
    }

## create()
     public Terrain create(int terrainType, Cell cell) {
        switch (terrainType) {
            case DuneTerrain.TERRAIN_SAND:
                return new Sand(theme);
            case DuneTerrain.TERRAIN_ROCK:
                return new Rock(theme);
            case DuneTerrain.TERRAIN_SAND_HILL:
                return new SandHill(theme);
            case DuneTerrain.TERRAIN_SPICE:
                return new Spice(theme, cell, 100);
            case DuneTerrain.TERRAIN_MOUNTAIN:
                return new Mountain(theme);
            case DuneTerrain.TERRAIN_SPICE_HILL:
                return new SpiceHill(theme, cell, 100);
            case DuneTerrain.CONCRETE:
                return new ConcreteSlab(theme);
            default:
                throw new IndexOutOfBoundsException("Invalid value for terrainType: " + terrainType);
        }
    }
Returns a [Terrain](https://github.com/josh-stevens/dune2themaker4j/wiki/Interfaces:-1-~-Terrain) object of a specified type. The options are:
* Sand
* Rock
* SandHill
* Spice
* Mountain
* SpiceHill
* ConcreteSlab
