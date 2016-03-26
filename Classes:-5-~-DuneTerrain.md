# DuneTerrain
This is an abstract class implemented by the following classes:
* [ConcreteSlab](https://github.com/josh-stevens/dune2themaker4j/wiki/Terrains:-1-~-ConcreteSlab)
* Mountain
* Rock
* Sand
* SandHill
* Spice
* SpiceHill

## Fields
    private final Theme theme;
    private Image tileImage;
    private MapEditor.TerrainFacing terrainFacing;
    private boolean produceTileImage = true;

    public static final int TERRAIN_SAND = 0;
    public static final int TERRAIN_SAND_HILL = 2;
    public static final int TERRAIN_ROCK = 1;
    public static final int TERRAIN_SPICE = 3;
    public static final int TERRAIN_MOUNTAIN = 4;
    public static final int TERRAIN_SPICE_HILL = 5;
    public static final int CONCRETE = 6;

## DuneTerrain() constructor
    public DuneTerrain(Theme theme) {
        this.theme = theme;
        this.terrainFacing = MapEditor.TerrainFacing.FULL;
    }
A new DuneTerrain object requires a theme (spritesheet/skin). By default, the terrainFacing is set to FULL (no sand).

## setFacing()
    public DuneTerrain setFacing(MapEditor.TerrainFacing terrainFacing) {
        this.terrainFacing = terrainFacing;
        this.produceTileImage = true;
        return this;
    }
Changes the terrainFacing field to one of the options specified in the MapEditor TerrainFacing enum. A new tile image will have to be produced after calling this method, taken care of by the produceTileImage flag.

## getTileImage()
    public Image getTileImage() {
        if (produceTileImage) {
            this.tileImage = makeTileImage(terrainFacing);
            this.produceTileImage = false;
        }
        return tileImage;
    }
This method returns the tile image associated with the DuneTerrain object.

## getTerrainFacing()
    public MapEditor.TerrainFacing getTerrainFacing() {
        return terrainFacing;
    }
Getter function for the DuneTerrain's terrainFacing property.

## isSame()
    public boolean isSame(Terrain terrain) {
        if (terrain instanceof EmptyTerrain) return true; // WEIRD!?
        return this.getClass().equals(terrain.getClass());
    }
Check if the terrain is of the same type (not necessarily the same image or terrainFacing direction).

## makeTileImage()
    private Image makeTileImage(MapEditor.TerrainFacing terrainFacing) {
        return theme.getFacingTile(getTerrainType(), terrainFacing);
    }
Returns the appropriate Image associated with this DuneTerrain object.

## isPassable()
    public boolean isPassable(Entity entity) {
        return true;
    }
By default, terrain is passable.