# Theme
This class is instantiated by the main Game class and passed to the DuneTerrainFactory constructor. Different spritesheets could potentially be loaded by this class to create a new "skin" for the game.

## Fields
    private SpriteSheet spriteSheet;

    // needed for spritesheet
    private final Image image;
    private int tileSize;

## Theme() constructor
    public Theme(Image image, int tileSize) {
        this.image = image;
        this.tileSize = tileSize;
    }

## getFacingTile()
    public Image getFacingTile(int row, MapEditor.TerrainFacing facing) {
        if (spriteSheet == null) {
            this.spriteSheet = new SpriteSheet(image, tileSize, tileSize);
        }
        int column = facing.ordinal();
        return this.spriteSheet.getSprite(column, row);
    }
Notice that the spriteSheet object isn't instantiated until this method is called for the first time. This method gets a tile from the tile sheet "facing" a certain direction, meaning that it will have sand in that direction. There are 16 directions a tile can be facing, listed in the MapEditor.TerrainFacing enum:

    public enum TerrainFacing {
        FULL, // completely surrounded
        LEFT,
        RIGHT,
        TOP,
        BOTTOM,
        TOP_LEFT,
        RIGHT_BOTTOM,
        TOP_RIGHT,
        BOTTOM_LEFT,
        SINGLE, // no neighbours of same 'type'
        TOP_BOTTOM,
        TOP_RIGHT_BOTTOM,
        TOP_BOTTOM_LEFT,
        RIGHT_BOTTOM_LEFT,
        TOP_RIGHT_LEFT,
        RIGHT_LEFT
    }
